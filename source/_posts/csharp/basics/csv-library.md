---
title: 【C# 實作 09】CSV：編譯 Expression 快取、Span 解析與位移索引的讀寫函式庫
date: 2026-12-19 10:00:00
updated: 2026-12-19 10:00:00
cover: assets/csharp-cover.jpg
categories:
  - C#
  - 語言基礎
tags:
  - C#
  - 反射
  - Expression Tree
  - 泛型
  - 設計模式
---

記帳本和平行讀寫實驗都用到了我自己寫的 `CSV` 類別庫，但那兩篇裡用的都是舊版。後來我把它獨立成一個專案，加上用 Expression 編譯的存取器快取、`Span` 解析、批次位移索引與 `Seek` 讀取，並用 BenchmarkDotNet 量過新舊寫法的差距。這篇整理它的演進與實測數據。

<!-- more -->

# 專案簡介

- 平台：**.NET Framework 4.8**、類別庫（`OutputType` 為 `Library`）
- NuGet：`Newtonsoft.Json` 13.0.4（讀寫索引檔）、`System.Memory` 4.6.3（讓 .NET Framework 也能用 `ReadOnlySpan<char>`）
- 對外入口：`CSVHelper` 的靜態泛型方法，`T` 的屬性名稱就是 CSV 欄位名稱
- 另有一個 `BenchMark_NET_Framework` Console 專案，用 BenchmarkDotNet 0.15.8 比較新舊讀寫寫法

同一個函式庫在課程中出現過三個版本，能力是一步一步加上去的：

| 版本 | 讀取 | 寫入 | 大檔案 |
| --- | --- | --- | --- |
| AccountingApp 內的 `CSV` | `Read`：`Split` + `PropertyInfo.SetValue` | `Write` / `WriteList`：依標頭狀態選 Writer | `Read(path, startIndex, batchSize)` 從頭跳行 |
| ParallelProcessing 內的 `CSV` | 新增 `OptimizeRead`：`AsSpan` + 編譯過的 setter | 新增 `OptimizeWrite`：`StringBuilder` + 編譯過的 getter | 同上 |
| 獨立的 `CSV` 專案（本篇） | 同上 | 同上 | 新增 `BuildBatchIndex`、`SeekRead`、`MpdOptimizeRead` |

# 架構與功能

```text text
CSV/
├── CSVHelper.cs          所有讀寫方法、Accessors<T> 快取、批次索引
├── HeaderManager.cs      CheckHeader<T>：判斷檔案目前的標頭狀態
├── AWriter.cs            Writer 抽象基底
├── Writers/              NoHeader / AddHeader / AppendData 三種 Writer
├── Enums/HeaderType.cs   標頭狀態列舉，值對應 Writer 類別名稱
├── Models/AccountsModel.cs  測試用資料模型
└── Program.cs            測試用 Main
```

舊的 `Read` / `Write` 系列都保留著，新方法以 `Optimize` 開頭或另外命名，呼叫端可以逐步換過去。

# 核心知識點

## 1. 用 Expression 編譯 setter / getter，取代每次反射

舊版 `Read` 每一列、每一個欄位都呼叫一次 `PropertyInfo.SetValue`：

```csharp csharp
for (int i = 0; i < properties.Length; i++)
{
    properties[i].SetValue(obj, dataColumn[properties[i].Name]);
}
```

反射呼叫每次都要做型別檢查與參數包裝，千萬筆資料乘上每列 6 個欄位，成本就很可觀。新版改成在第一次用到某個型別時，用 Expression Tree 組出「把 `object` 轉型後呼叫屬性 set 方法」的運算式，再 `Compile()` 成委派：

```csharp csharp
delegate void SetterDelegate(object data, object value);

static SetterDelegate CreateSetter(PropertyInfo property)
{
    var targetParm = Expression.Parameter(typeof(object));
    var valueParm = Expression.Parameter(typeof(object));

    Expression castTarget = Expression.Convert(targetParm, property.DeclaringType);
    Expression castvalue = Expression.Convert(valueParm, property.PropertyType);

    MethodCallExpression methodCallExpression = Expression.Call(castTarget, property.GetSetMethod(), castvalue);

    SetterDelegate setter = Expression.Lambda<SetterDelegate>(methodCallExpression, targetParm, valueParm).Compile();

    return setter;
}
```

等同於在執行期寫出 `(data, value) => ((AccountsModel)data).Money = (string)value` 這樣的程式碼，編譯之後呼叫起來就和一般委派差不多快。getter 的 `CreateGetter` 也是同樣作法，只是改呼叫 `GetGetMethod()`。

編譯本身很貴，所以要快取。這裡用的是**泛型靜態類別**：

```csharp csharp
// 每個 T 各自一份快取，CLR 保證型別初始化只執行一次且執行緒安全
static class Accessors<T>
{
    public static readonly PropertyInfo[] Properties = typeof(T).GetProperties();
    public static readonly SetterDelegate[] Setters = Properties.Select(CreateSetter).ToArray();
    public static readonly GetterDelegate[] Getters = Properties.Select(CreateGetter).ToArray();
}
```

`Accessors<AccountsModel>` 與 `Accessors<DataModel>` 是兩個不同的封閉型別，各自有一份靜態欄位，不需要 `Dictionary<Type, ...>` 加 lock；平行讀寫時多個批次同時第一次碰到同一個 `T`，初始化也只會跑一次。

和{% post_link csharp/basics/automapper '【C# 實作 07】AutoMapper' %}比較：那篇是把 Lambda 當成語法樹「讀」出來再自己求值，這裡則是反過來，用程式「組」出語法樹再編譯。我在那篇的小結提過「沒有快取、每次轉換都在做反射」，這個函式庫就是把快取補上的版本。

## 2. 依標頭狀態選 Writer：列舉名稱就是類別名稱

`Write` / `WriteList` 寫入前會先判斷檔案目前的標頭狀態，再用列舉值組出 Writer 的類別名稱：

```csharp csharp
HeaderType type = HeaderManager.CheckHeader<T>(path);
Type tp = Type.GetType($"CSV.Writers.{type.ToString()}Writer");
AWriter writer = (AWriter)Activator.CreateInstance(tp);
writer.AddData(path, objList);
```

`HeaderType` 列舉的三個值分別交給 `NoHeaderWriter`（空檔案：先寫標頭再寫資料）、`AddHeaderWriter`（讀出全部舊資料，補上標頭後整檔重寫）、`AppendDataWriter`（直接附加）。新增一種情境只要加列舉值和對應的類別，和 AutoMapper 的 Converter 分派是同一招。

`CheckHeader` 判斷「第一列是不是完整標頭」的方式很特別：把每個屬性的索引加總當成目標值 `total`，再用 `line.Split(',').Sum(...)` 把第一列各欄位名稱對應到的索引加總，小於 `total` 就是 `AddHeader`。這樣就能分辨「第一列是資料」與「第一列是完整標頭」。

另外，`OptimizeWrite` 並沒有走這套 Writer：它只在檔案長度為 0 時先寫一列標頭，其餘一律附加。

## 3. AsSpan 切欄位：不產生中間的字串陣列

`line.Split(',')` 每列都會配置一個 `string[]` 加上每個欄位各一個字串。`OptimizeRead` 改成把整列當成 `ReadOnlySpan<char>`，自己掃逗號，遇到逗號或最後一個字元時才切出那一段交給 setter：

```csharp csharp
while (!reader.EndOfStream)
{
    T obj = new T();
    string line = reader.ReadLine();
    ReadOnlySpan<char> data = line.AsSpan();

    int fieldStart = 0;
    int length = 0;
    int fieldIndex = 0;

    for (int i = 0; i < data.Length; i++)
    {
        if (data[i] == ',' || i == data.Length - 1)
        {
            setters[fieldIndex](obj, data.Slice(fieldStart, data[i] == ',' ? length : length + 1).ToString());
            length = 0;
            fieldIndex++;
            fieldStart = i + 1;
        }
        else
        {
            length++;
        }
    }

    objs.Add(obj);
}
```

`Slice` 只是記錄起點與長度，不會複製字元；最後的 `ToString()` 才真正配置欄位字串，所以省下的是 `string[]` 以及 `Split` 內部的暫存。另外它用 `setters[fieldIndex]` 依**欄位位置**對應屬性，不再像舊版那樣先讀標頭、建 `Dictionary<string, string>` 再依名稱查找，前提是檔案欄位順序必須和 `T` 的屬性順序一致。

寫入端的 `OptimizeWrite` 也是同樣思路：用快取的 getter 取值 `builder.Append(getters[i](obj))`，整批共用同一個 `StringBuilder` 與 `char[]` 緩衝區，`builder.CopyTo` 到緩衝區後用 `streamWriter.WriteLine(buffer, 0, builder.Length)` 寫出，每列寫完就 `Clear()`，不必每列 `ToString()` 產生新字串。

## 4. 批次位移索引 + Seek：不用再從頭跳行

{% post_link csharp/basics/parallel-processing '【C# 實作 08】ParallelProcessing' %}的分批讀取用的是 `Read(path, startIndex, batchSize)`（目前那個專案的程式已改呼叫 `OptimizeRead` 的同名多載），兩者都是從檔頭開始 `ReadLine()`，一路跳過 `startIndex` 列才開始讀。第 15 批就得先讀過前 1,400 萬列，批次越後面，白讀的列越多。

解法是先花一次時間掃過整個檔案，記下每批第一筆資料在檔案中的 **byte 位置**，之後要讀第 N 批就直接 `Seek` 過去。`BuildBatchIndex` 先讀檔頭 4096 byte 探測兩件事：開頭有沒有 UTF-8 BOM（`encoding.GetPreamble()`，有的話起始位置從 BOM 長度算起），以及第一個 `\n` 前面是不是 `\r`（決定換行佔 1 還是 2 byte）。接著逐列累加「這一列的 UTF-8 byte 數 + 換行長度」，每遇到批次的第一筆就記下目前位置：

```csharp csharp
using (StreamReader reader = new StreamReader(csvPath))
{
    string line = reader.ReadLine();
    if (line != null)
        currentPosition += encoding.GetByteCount(line) + newLineByteLength;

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
}
```

這裡不能用字元數，因為 `Seek` 的單位是 byte，中文等非 ASCII 字元在 UTF-8 佔多個 byte。結果是一個 `Dictionary<int, long>`（key 是每批第一筆的資料編號，value 是 byte 位置），用 `JsonConvert.SerializeObject` 存成和 CSV 同名的 `.json`。程式裡還留著註解掉的前一版：直接在 byte 緩衝區找 `\n`，輸出成二進位的 `.mpd` 檔。

`SeekRead` 讀回索引後，用相鄰兩批的 key 相減算出這批有幾筆，`Seek` 到位置後才建立 `StreamReader`：

```csharp csharp
long batchOffset = batchOffsets[batchStarts[batchNumber]];
int batchSize = batchNumber + 1 < batchStarts.Count
    ? batchStarts[batchNumber + 1] - batchStarts[batchNumber]
    : int.MaxValue;

// ...

using (FileStream csvStream = new FileStream(csvPath, FileMode.Open, FileAccess.Read, FileShare.Read))
{
    csvStream.Seek(batchOffset, SeekOrigin.Begin);
    using (StreamReader reader = new StreamReader(csvStream, Encoding.UTF8))
    {
        while (!reader.EndOfStream && objs.Count < batchSize)
        {
            // ...（和 OptimizeRead 相同的 Span 解析）
        }
    }
}
```

順序很重要：如果先建立 `StreamReader` 再移動底層 Stream，reader 內部已經緩衝的資料就會和新位置對不上，要額外呼叫 `DiscardBufferedData()`（`ReadLinesFromPosition` 就是這樣寫的）。最後一批沒有下一個 key，所以用 `int.MaxValue` 讀到檔尾。`FileShare.Read` 則讓多個批次可以同時開同一個檔案。

# 效能實測：BenchmarkDotNet

`BenchMark_NET_Framework` 專案沒有參考 `CSV` 類別庫，而是把兩種寫法的核心迴圈複製進來，各重複處理 100 萬次，並加上 `[MemoryDiagnoser]` 量記憶體配置。讀取端每次解析同一列 `"1,Alexia,Wem,awem0@stanford.edu,Female,193.114.142.200"`，寫入端每次輸出同一個 6 個屬性都是 `"123"` 的 `TestClass` 物件。讀取的舊寫法是 `data.Split(',')` 加上 `type[i].SetValue(testClass, datas[i])`，`OptimizeRead` 則是第 3 節的 Span 迴圈加上靜態快取的 setter。寫入端的舊寫法用 `GetValue` 取值、`a += "," + b` 串字串，新寫法用快取的 getter 加重複使用的 `StringBuilder`。

測試環境（取自報告檔）：

```text text
BenchmarkDotNet v0.15.8, Windows 10 (10.0.19045.6466/22H2/2022Update)
Intel Core i7-8550U CPU 1.80GHz (Max: 1.99GHz) (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
  [Host]     : .NET Framework 4.8.1 (4.8.9310.0), X86 LegacyJIT
  DefaultJob : .NET Framework 4.8.1 (4.8.9310.0), X86 LegacyJIT
```

讀取（`Read_VS_OptimizeRead`）：

| Method | Mean | Error | StdDev | Gen0 | Allocated |
| --- | ---: | ---: | ---: | ---: | ---: |
| Read | 2,221.4 ms | 44.37 ms | 39.33 ms | 173000.0000 | 695.3 MB |
| OptimizeRead | 490.3 ms | 9.71 ms | 23.44 ms | 52000.0000 | 210.11 MB |

寫入（`Write_VS_OptimizeRead`）：

| Method | Mean | Error | StdDev | Median | Gen0 | Allocated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Write | 1,338.0 ms | 24.80 ms | 49.54 ms | 1,313.3 ms | 89000.0000 | 376550544 B |
| OptimizeWrite | 160.6 ms | 3.00 ms | 3.57 ms | 159.8 ms | - | - |

幾點觀察：

- 讀取的平均時間從 2,221.4 ms 降到 490.3 ms，不到原本的四分之一；配置量從 695.3 MB 降到 210.11 MB。剩下的 210.11 MB 主要來自每個欄位 `ToString()` 出來的字串與 `new TestClass()`，這部分本來就省不掉
- 寫入的平均時間從 1,338.0 ms 降到 160.6 ms，不到原本的八分之一；`OptimizeWrite` 的 Gen0 與 Allocated 都是 `-`，迴圈中沒有新的配置，因為 `StringBuilder` 和 `char[]` 都是重複使用的靜態欄位
- 這兩組都**沒有碰到檔案**，量的是「解析／組出一列」的成本。兩邊的寫法也不只差在「反射 vs 編譯委派」：舊版 `Read` 在迴圈裡每次都呼叫 `GetProperties()`，舊版 `Write` 用字串 `+=`，`OptimizeWrite` 則不產生最後的字串，所以差距是這些寫法差異加起來的結果
- 執行環境是 X86 LegacyJIT（32 位元），換成 x64 或 .NET 8 數字會不同

# 小結

這個函式庫是我把「效能」從感覺變成數字的第一個專案：先找出熱點（每欄一次反射、每列一個 `string[]`、每批從頭跳行），再分別用編譯過的 Expression 委派、泛型靜態快取、`Span` 與 byte 位移索引解決，最後用 BenchmarkDotNet 驗證。也學到讀 benchmark 數字時，要先弄清楚兩邊實際差在哪些寫法。

下一篇會把 ParallelProcessing 搬到 .NET 8，看看同樣的平行讀寫在新的執行環境下表現如何。

---

- 系列目錄：{% post_link csharp/csharp-course-review 'C# 課程實作總整理' %}
- 上一篇：{% post_link csharp/basics/parallel-processing '【C# 實作 08】ParallelProcessing' %}
- 下一篇：{% post_link csharp/basics/parallel-processing-net8 '【C# 實作 10】ParallelProcessing_NET8' %}
