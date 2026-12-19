---
title: 【C# 實作 10】ParallelProcessing_NET8：Parallel.ForAsync 與索引 Seek 讀取
date: 2026-12-19 10:10:00
updated: 2026-12-19 10:10:00
cover: assets/csharp-cover.jpg
categories:
  - C#
  - 語言基礎
tags:
  - C#
  - 非同步
  - 效能
---

這篇是 {% post_link csharp/basics/parallel-processing '【C# 實作 08】ParallelProcessing' %} 的續集。上一篇在 .NET Framework 4.8 上做完千萬筆 CSV 的平行讀寫實驗，最大的瓶頸其實是「讀取」：批次越後面，要跳過的列越多。這次把專案搬到 .NET 8，改用 `Parallel.ForAsync`、換上優化過的讀寫方法，最後再加上「批次索引 + Seek」直接跳到每批的起點，並分別在 Debug 與 Release 下各跑一輪。

<!-- more -->

# 專案簡介

- 平台：**.NET 8**（`net8.0`）、Console，開啟 `ImplicitUsings` 與 `Nullable`
- 參考：自己寫的 `CSV` 類別庫（專案參考 `..\CSV\CSV.csproj`），以及 NuGet 套件 `Newtonsoft.Json` 13.0.4（索引檔用 JSON 存）
- 資料：沿用上一篇的 `MOCK_DATA_{筆數}.csv`，欄位為 `id`、`first_name`、`last_name`、`email`、`gender`、`ip_address`
- 實驗環境：同樣是 i7-8550U（4 核 8 執行緒）、32 GB RAM
- 批次大小固定 100 萬筆，同時最多 6 批

CSV 類別庫本身的寫法（委派取代反射、`AsSpan` 切欄位、`StringBuilder` 寫入，以及 BenchmarkDotNet 的比較）放在 {% post_link csharp/basics/csv-library '【C# 實作 09】CSV' %}，這篇只講平行處理這一側用到的部分。

# 和上一篇的差別

| | 08（.NET Framework 4.8） | 10（.NET 8） |
| --- | --- | --- |
| 平行 API | `Parallel.For` | `Parallel.ForAsync`，`Main` 改成 `async Task` |
| 讀取 | `CSVHelper.Read<T>(path, startIndex, batchSize)` | 先換成 `OptimizeRead`，最後改成 `SeekRead<T>(path, batchNumber)` |
| 寫入 | `CSVHelper.WriteList` | `CSVHelper.OptimizeWrite` |
| 筆數 | 每次改程式裡的 `count` | 一個 `counts` 清單從 100 萬跑到 1 億，也能用命令列參數只跑一個筆數 |
| 記憶體 | 表格裡手動填 | 程式直接印出 `Process.PeakWorkingSet64` |

# 核心知識點

## 1. Parallel.ForAsync

.NET 8 新增了 `Parallel.ForAsync`，用法和 `Parallel.For` 幾乎一樣，差別是回傳 `Task`、可以 `await`，委派的簽章變成 `(index, CancellationToken) => ValueTask`：

```csharp csharp
// 每批處理，同時最多 6 批
await Parallel.ForAsync(0, batchCount, new ParallelOptions() { MaxDegreeOfParallelism = 6 }, (batchNumber, token) =>
{
    string outputPath = $"{outputDir}/{count}/MOCK_DATA_{count}.csv";

    Stopwatch stopwatch = Stopwatch.StartNew();
    List<DataModel> batch = CSVHelper.SeekRead<DataModel>(inputPath, batchNumber);
    readTimes[batchNumber] = stopwatch.ElapsedMilliseconds / 1000.0;

    stopwatch.Restart();
    lock (a)
    {
        CSVHelper.OptimizeWrite(outputPath, batch);
    }
    writeTimes[batchNumber] = stopwatch.ElapsedMilliseconds / 1000.0;
    return ValueTask.CompletedTask;
}); // Parallel.For 會等全部的批次都做完才往下
```

這裡的讀寫都是同步方法，委派裡沒有任何 `await`，所以最後直接 `return ValueTask.CompletedTask`。`ForAsync` 「等待 I/O 時把執行緒讓出來」的好處，要搭配 `ReadLineAsync`、`WriteLineAsync` 這類非同步讀寫才會出現。

`lock`、`MaxDegreeOfParallelism = 6`、`readTimes[batchNumber]` 各寫各的格子、用 `Medium` 取中位數，這些都和上一篇相同。

## 2. 一次跑完所有筆數，或一個行程只跑一個

上一篇每換一個筆數就要改程式重跑；這次把要測的筆數放進清單，並允許用命令列參數指定單一筆數：

```csharp csharp
List<int> counts = new List<int>()
{
    1_000_000, 2_000_000, 3_000_000,4_000_000,5_000_000,7_500_000,10_000_000,12_000_000,13_000_000,14_000_000,15_000_000,20_000_000,24_000_000,
    30_000_000,40_000_000,45_000_000,48_000_000,50_000_000,54_000_000,60_000_000,72_000_000,80_000_000,100_000_000
};

// 有傳參數就只跑那個筆數（每個筆數各開一個行程，記憶體峰值才不會累積）
List<int> runCounts = args.Length > 0 ? [int.Parse(args[0])] : counts;
foreach (int count in runCounts)
{
    // ...
}
```

`[int.Parse(args[0])]` 是 C# 12 的集合運算式（collection expression），可以直接產生只有一個元素的 `List<int>`。

記憶體改成由程式自己印：

```csharp csharp
long peakMemoryMb = Process.GetCurrentProcess().PeakWorkingSet64 / 1024 / 1024;
Console.WriteLine($"| {count.ToString("N0")} | {readTimeMedium} | {writeTimeMedium} | {totalTime} | {peakMemoryMb} |");
```

`PeakWorkingSet64` 是整個行程從啟動到現在的**峰值**，不會因為上一個筆數跑完就歸零。所以若在同一個行程裡連續跑多個筆數，後面的數字會被前面的峰值蓋住；註解裡寫的「每個筆數各開一個行程」就是為了這點。

## 3. 為什麼讀取會越來越慢

上一篇 Parallel.For・lock 組的讀取中位數，從 1,500 萬筆的 9.914 秒一路長到 1 億筆的 29.395 秒。原因在讀取方法本身：要讀第 N 批，得從檔案開頭一列一列讀過去，把前面的列跳掉：

```csharp csharp
// 跳過標題列
reader.ReadLine();

int dataIndex = 0;
while (!reader.EndOfStream && objs.Count < batchSize)
{
    string line = reader.ReadLine();

    if (dataIndex < startIndex)
    {
        dataIndex++;
        continue;
    }
    // ...
}
```

這是 `OptimizeRead(path, startIndex, batchSize)`；它把切欄位改成 `AsSpan`，但「從頭跳過」的結構和原本的 `Read` 一樣。1 億筆時最後一批要先讀過 9,900 萬列才開始做事，批次越後面越吃虧。

## 4. 批次索引 + SeekRead

解法是先掃一次檔案，把**每一批第一筆資料在檔案中的 byte 位置**記下來，存成和 CSV 同名的 `.json` 索引檔。`BuildBatchIndex` 一列一列累加 byte 數，每到批次的開頭就記一筆：

```csharp csharp
int dataLineIndex = 0;
while ((line = reader.ReadLine()) != null)
{
    if (dataLineIndex % batchSize == 0)
    {
        batchOffsets[dataLineIndex] = currentPosition;
    }

    currentPosition += encoding.GetByteCount(line) + newLineByteLength;
    dataLineIndex++;
}
```

`StreamReader` 有緩衝區，`BaseStream.Position` 不代表「目前讀到哪一列」，所以位置是自己用 `Encoding.UTF8.GetByteCount` 加上換行長度算出來的；方法開頭還會先檢查 BOM、判斷換行是 `\n` 還是 `\r\n`。

讀取時由批次編號查出起點，直接 `Seek` 過去，只讀這一批：

```csharp csharp
// key = 每批第一筆的資料編號，value = 該筆在檔案中的 byte 位置
Dictionary<int, long> batchOffsets = JsonConvert.DeserializeObject<Dictionary<int, long>>(File.ReadAllText(indexPath));
List<int> batchStarts = batchOffsets.Keys.OrderBy(k => k).ToList();
// ...
long batchOffset = batchOffsets[batchStarts[batchNumber]];
// ...
using (FileStream csvStream = new FileStream(csvPath, FileMode.Open, FileAccess.Read, FileShare.Read))
{
    csvStream.Seek(batchOffset, SeekOrigin.Begin);
    using (StreamReader reader = new StreamReader(csvStream, Encoding.UTF8))
    {
        while (!reader.EndOfStream && objs.Count < batchSize)
        {
            // 一列轉成一個物件 ...
        }
    }
}
```

先 `Seek` 再建立 `StreamReader`，緩衝區就是從新位置開始填，不會讀到舊資料。每一批各開一個 `FileStream`，並以 `FileShare.Read` 允許其他批次同時開啟同一個檔案讀取。

要注意的是，主程式的迴圈裡**沒有**呼叫 `BuildBatchIndex`；索引檔不存在時 `SeekRead` 會丟出「索引檔不存在，請先呼叫 BuildBatchIndex」。也就是說，量到的總時間不含建立索引的那次全檔掃描。`Program.cs` 裡被註解掉的「查第 N 筆示範」則示範了另一種用法：用 `target / batchSize * batchSize` 找到所屬批次的起點，Seek 過去後只再跳過批內的幾列。

# 實驗數據

README 裡循序、Task、Parallel.For、實驗 2 與「以 350 萬為一批次」的表格大多和上一篇相同（只有 Parallel.For・lock 的 5,000 萬筆那列被重測過，數字改成 166.774 秒），這裡只整理 .NET 8 新增的四組。全部都是 lock 版、批次 100 萬筆：

- **ForAsync + OptimizeR/W（Debug）**
- **OptimizeR/W（Release）**
- **OptimizeR/W + seek（Debug）**
- **OptimizeR/W + seek（Release）**

再加上上一篇的 Parallel.For・lock 組當對照，這一欄用的是上一篇當時記錄的數字。數值中過長的浮點數尾巴（例如 `7.112500000000001`）只取到有效位數。

## 總完成時間（秒）

| 筆數 | 08・Parallel.For | ForAsync・Debug | Release | seek・Debug | seek・Release |
| --- | --- | --- | --- | --- | --- |
| 1,000,000 | 3.728 | 2.852 | 2.829 | 2.131 | 1.735 |
| 10,000,000 | 22.877 | 18.64 | 19.285 | 12.896 | 12.381 |
| 15,000,000 | 36.17 | 27.279 | 34.093 | 19.991 | 17.357 |
| 30,000,000 | 87.984 | 73.008 | 85.693 | 39.267 | 34.785 |
| 50,000,000 | 176.46 | 161.147 | 196.406 | 70.217 | 64.186 |
| 100,000,000 | 537.184 | 446.672 | 651.315 | 141.23 | 150.273 |

## 讀取中位數（秒）

| 筆數 | 08・Parallel.For | ForAsync・Debug | Release | seek・Debug | seek・Release |
| --- | --- | --- | --- | --- | --- |
| 1,000,000 | 2.784 | 2.441 | 2.308 | 1.761 | 1.46 |
| 15,000,000 | 9.914 | 8.916 | 9.872 | 6.439 | 5.801 |
| 50,000,000 | 17.2585 | 17.0455 | 18.0795 | 7.17 | 6.1745 |
| 100,000,000 | 29.395 | 26.012 | 29.24 | 7.067 | 7.1125 |

## 寫入中位數（秒）

| 筆數 | 08・Parallel.For | ForAsync・Debug | Release | seek・Debug | seek・Release |
| --- | --- | --- | --- | --- | --- |
| 1,000,000 | 0.926 | 0.312 | 0.51 | 0.36 | 0.206 |
| 15,000,000 | 2.813 | 0.713 | 1.029 | 1.112 | 1.433 |
| 100,000,000 | 1.6845 | 0.7415 | 0.819 | 1.4905 | 2.322 |

## 峰值記憶體（MB）

seek 兩組每個筆數都有記錄（用 `PeakWorkingSet64`），Release 非 seek 組沒有記錄：

| 筆數 | 08・Parallel.For | ForAsync・Debug | seek・Debug | seek・Release |
| --- | --- | --- | --- | --- |
| 1,000,000 | 412 | 410 | 391 | 392 |
| 15,000,000 | 2500 | 3000 | 2991 | 3419 |
| 100,000,000 | 2500 | — | 3681 | 4186 |

## 觀察

- **Seek 讓讀取不再隨筆數變慢**。非 seek 的三組，讀取中位數都從 1,500 萬筆的 9 秒左右長到 1 億筆的 26～29 秒；seek 兩組從 2,000 萬到 1 億筆都落在 5.6～7.2 秒之間。這正好對應第 3 節「從頭跳過」的問題。
- **總時間差距在大筆數時最明顯**。1 億筆時，上一篇是 537.184 秒，seek・Debug 是 141.23 秒，依這兩個數字算約 3.8 倍；1,000 萬筆時是 22.877 秒對 12.896 秒，差距就小很多。
- **OptimizeWrite 讓寫入中位數下降**。只換讀寫方法、還沒 seek 的 ForAsync・Debug 組，寫入中位數在每一列都比上一篇低（例如 1 億筆 1.6845 → 0.7415）。換成 seek 之後寫入中位數反而又升到 1～2 秒。寫入的計時是從進入 `lock` 之前開始的，所以數字裡包含了排隊等鎖的時間；我的推測是讀取變快之後，批次更密集地搶同一把鎖，但目前的資料無法證明。
- **Release 沒有穩定比 Debug 快**。seek 組在 1,000 萬筆以下 Release 都比較快，但 54,000,000 筆（75.955 對 79.257）和 1 億筆（141.23 對 150.273）反而是 Debug 快；非 seek 組在大筆數時 Release 甚至慢很多（1 億筆 446.672 對 651.315）。這個程式大部分時間花在磁碟 I/O 與等鎖，編譯最佳化能省的 CPU 時間有限，而且每組都只跑一次，這種差距很可能是當下系統狀態的雜訊，不足以下「Release 比較慢」的結論。
- **記憶體峰值變高**。seek 兩組在 2,000 萬筆以上都在 3,500～4,200 MB 之間，上一篇有記錄的都是 2,500 MB。不過量法不同：新的是程式印出的行程峰值，上一篇的量法當時沒有記下來，兩者不宜直接比較。

# 小結

上一篇學到的是怎麼「平行」，這一篇學到的是平行之後，真正的瓶頸往往在演算法本身。`Parallel.ForAsync` 換起來幾乎沒有成本，優化讀寫也讓每批省了一些時間，但讓 1 億筆總時間大幅下降的，是「不要每批都從頭讀」這個想法：花一次全檔掃描建立索引，之後每一批都能直接 Seek 到起點。另一個收穫是對數據保持保守：Release 不一定比較快、記憶體量法換了就不能直接比。

---

- 系列目錄：{% post_link csharp/csharp-course-review 'C# 課程實作總整理' %}
- 上一篇：{% post_link csharp/basics/csv-library '【C# 實作 09】CSV' %}
- 下一篇：{% post_link csharp/basics/linq-591-rent '【C# 實作 11】591RentPractice' %}
