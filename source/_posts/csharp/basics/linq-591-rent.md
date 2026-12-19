---
title: 【C# 實作 11】591RentPractice：用租屋資料練 LINQ 30 題
date: 2026-12-19 10:20:00
updated: 2026-12-19 10:20:00
cover: assets/csharp-cover.jpg
categories:
  - C#
  - 語言基礎
tags:
  - C#
  - LINQ
  - 學習筆記
---

這個專案是一份 LINQ 練習題：用一批自己編的「租屋物件」假資料，從最簡單的篩選排序，一路寫到分組、中位數、迴歸斜率，共 30 題。這篇把題目依用到的寫法分類，挑幾題代表性的程式碼。

<!-- more -->

# 專案簡介

- 平台：**.NET Framework 4.8**、Console
- NuGet 套件：**Newtonsoft.Json**，只用來 `JsonConvert.SerializeObject(item)` 把查詢結果印出來看
- 題目主題借用租屋網站「591」的名字，資料全部是手打的範例資料，不是真實物件

```text text
591RentPractice/
├── RentalListing.cs   資料模型（一筆租屋物件）
├── RentalDatas.cs     GetData() 回傳寫死的範例資料
└── Program.cs         Main 裡依序寫 Q1～Q30
```

## 資料模型

`RentalListing` 是很單純的類別，除了地點、類型、租金、坪數這些欄位，其餘十幾個 `bool` 是設備與條件，後面很多題都是在對這些 `bool` 做統計：

```csharp csharp
public class RentalListing
{
    public string LocationCity { get; set; }       // 城市，例如：桃園市
    public string LocationDistrict { get; set; }   // 區，例如：中壢區、楊梅區
    public string Type { get; set; }               // 類型：整層住家 / 獨立套房 / 分租套房 / 雅房
    public int Rent { get; set; }                  // 租金（元）
    public int Rooms { get; set; }                 // 房間數
    public int Bathrooms { get; set; }             // 衛浴數
    public bool IsNearMRT { get; set; }            // 是否近捷運
    public bool IsNewlyListed { get; set; }        // 是否新上架
    public bool AllowsPets { get; set; }           // 可養寵物

    public bool ShortTermRent { get; set; }        // 可短期租賃
    public string BuildingType { get; set; }       // 型態：公寓 / 電梯大樓 / 透天厝 / 別墅 / 雅房
    public double SizePing { get; set; }           // 坪數
    public int Floor { get; set; }                 // 樓層
    public int TotalFloors { get; set; }           // 總樓層數
    public bool HasAC { get; set; }                // 有冷氣
    // ... HasWasher / HasFridge / HasWaterHeater / HasGas / HasInternet
    //     HasBed / HasParking / HasElevator / HasBalcony
}
```

`RentalDatas.GetData()` 直接 `return new List<RentalListing>() { ... }`，用物件初始設定式一筆一筆寫出來，大約 200 筆，分布在台北市 12 個行政區，每區 15～18 筆。`Main` 第一行取得資料後，每一題都對同一個 `List` 下查詢。

# 30 題總覽

題目文字取自 `Program.cs` 每題上方的註解（較長的有刪減）。

| 題號 | 題目 | 主要用法 |
|---|---|---|
| Q1 | 近捷運且可養寵物，依租金由低到高，取前 5 筆 | `Where`、`OrderBy`、`Take` |
| Q2 | 統計每個行政區有幾筆，依數量由多到少 | `GroupBy`、`Count`、`OrderByDescending` |
| Q3 | 整層住家且 30 坪以上，只顯示區域、租金、坪數 | `Where`、`Select` 匿名型別 |
| Q4 | 全部物件的平均、最高、最低租金 | `Average`、`Max`、`Min` |
| Q5 | 同時有冰箱、洗衣機、冷氣的物件總數 | `Where`、`Count` |
| Q6 | 依型態分組，算平均租金與平均坪數，依平均租金排序 | `GroupBy`、`Average` |
| Q7 | 每個行政區租金最高的一筆 | `GroupBy`、`Max`、`FirstOrDefault` |
| Q8 | 依租金分四段，統計各段數量 | `GroupBy`（自訂分組鍵）、`Count` |
| Q9 | 可開伙且不可養寵物，租金由高到低，取第 6–10 名 | `Where`、`OrderByDescending`、`Skip`、`Take` |
| Q10 | 有電梯與沒電梯兩組的平均租金差距 | `GroupBy(bool)`、`ToDictionary` |
| Q11 | 每種類型中坪數最小的物件 | `GroupBy`、`OrderBy`、`First` |
| Q12 | 各區提供網路的物件百分比（小數點兩位） | `GroupBy`、`Count(條件)` |
| Q13 | 衛浴 ≥ 2 且房間 ≥ 3，平均每坪租金最貴的前三區 | `Where`、`GroupBy`、`Average`、`Take` |
| Q14 | 新上架物件是否全部都有熱水器 | `Where`、`All` |
| Q15 | 依樓層區間分組，統計平均租金與數量 | `GroupBy`（自訂分組鍵）、`Count`、`Average` |
| Q16 | 各區「設備豐富度指數」，由高到低 | `GroupBy`、`Average`、`Convert.ToInt32(bool)` |
| Q17 | 每坪租金低於全體平均的物件 | 先 `Average` 再 `Where`、`Select` |
| Q18 | 「行政區 × 類型」雙層分組，只留平均租金高於 2 萬 | `GroupBy`（複合鍵）、`Average`、`Where` |
| Q19 | 依租金排序並加上名次 | `OrderByDescending`、`Select((x, i) => ...)` |
| Q20 | 每區與該區平均租金偏差最大的一筆 | `GroupBy`、`OrderBy`、`Average`、`Math.Abs` |
| Q21 | 有車位與沒車位兩組的數量、平均租金、平均坪數 | `GroupBy(bool)`、`Count`、`Average` |
| Q22 | 設備 ≥ 5 項但租金低於 1.5 萬，各區有幾筆 | `Where`、`GroupBy`、`Count` |
| Q23 | 依可否短租分兩份，各自依類型統計，存成 Dictionary | `GroupBy`、`ToDictionary`、巢狀 `GroupBy` |
| Q24 | 用 Zip 配對租金最高 5 筆與坪數最大 5 筆 | `OrderByDescending`、`Take`、`Zip`、`Select` 索引 |
| Q25 | 哪幾種類型在每一個行政區都至少有一筆 | `Distinct`、`GroupBy`、`All`、`Any` |
| Q26 | 坪數對租金的線性斜率 | `Average`、`Sum` |
| Q27 | 每區租金中位數，依中位數排序 | `GroupBy`、`Count`、`ElementAt`、`OrderBy` |
| Q28 | 每筆物件輸出「區 - 類型：設備清單」，用 Aggregate 串起來 | `Select`、`string.Join`、`Aggregate` |
| Q29 | 同區租金前 25% 但坪數後 25% 的物件 | `GroupBy`、`OrderBy`、`Take`、`Contains` |
| Q30 | 每區市場報告，一次 LINQ 查詢完成 | `GroupBy` + 多種聚合組合 |

# 依寫法分類

## 1. 篩選、排序、分頁

最基本的組合是 `Where` → `OrderBy` → `Take`。Q9 多了 `Skip`，「第 6–10 名」就是跳過 5 筆再取 5 筆，這也是分頁查詢的標準寫法：

```csharp csharp
var data11 = data.Where(x => (x.HasGas || x.HasWaterHeater) && !x.AllowsPets)
    .OrderByDescending(x => x.Rent)
    .Skip(5).Take(5);
```

Q19 用的是 `Select` 帶索引的多載，第二個參數就是元素位置，排序後加 1 就是名次：

```csharp csharp
var data21 = data.OrderByDescending(x => x.Rent)
    .Select((x, y) => new
    {
        Rank = y + 1,
        LocationDistrict = x.LocationDistrict,
        Rent = x.Rent
    });
```

Q14 的 `All` 回傳單一 `bool`。要留意空集合時 `All` 會回傳 `true`：如果沒有任何新上架物件，答案也會是「全部都有熱水器」。

## 2. 聚合：Average、Max、Min、Sum

Q4 直接對整個集合呼叫 `Average`、`Max`、`Min`。Q26 把斜率公式 `(Σxy − n·x̄·ȳ) / (Σx² − n·x̄²)` 拆成幾個聚合，算是把數學公式翻譯成 LINQ 的練習：

```csharp csharp
int n = data.Count;
double xBar = data.Average(x => x.SizePing);
double yBar = data.Average(x => (double)x.Rent);
double sumXY = data.Sum(x => x.SizePing * x.Rent);
double sumX2 = data.Sum(x => x.SizePing * x.SizePing);
double slope = (sumXY - n * xBar * yBar) / (sumX2 - n * xBar * xBar);
```

Q17 是「子查詢」的概念：先把全體平均算好存成變數，再拿去 `Where` 比較。如果把 `data.Average(...)` 直接寫在 `Where` 裡，每一筆都會重算一次平均。

## 3. GroupBy + 聚合

一半以上的題目都是 `GroupBy` 之後用 `Select` 把每一組變成一個匿名型別。`x.Key` 是分組依據，`x` 本身又是一個集合，可以繼續 `Count`、`Average`：

```csharp csharp
var data2 = data.GroupBy(x => x.LocationDistrict).Select(x => new
{
    LocationDistrict = x.Key,
    Count = x.Count()
}).OrderByDescending(x => x.Count);
```

Q10 用 `bool` 當分組鍵，只會有 `true`、`false` 兩組，再用 `ToDictionary` 轉成字典方便取值：

```csharp csharp
var elevatorDict = data
    .GroupBy(x => x.HasElevator)
    .ToDictionary(g => g.Key, g => g.Average(x => x.Rent));
var diff = Math.Abs(elevatorDict[true] - elevatorDict[false]);
```

Q16、Q22 需要「數有幾個 true」，作法是 `Convert.ToInt32(bool)` 轉成 0 或 1 再相加。

## 4. 自訂分組鍵與複合鍵

分組鍵不一定要是欄位，也可以是一段 Lambda 算出來的值。Q8 依租金區間回傳字串，相同字串的物件就會被分到同一組：

```csharp csharp
var data10 = data.GroupBy(x =>
{
    if (x.Rent < 10000) return "1萬以下";
    if (x.Rent >= 10000 && x.Rent < 30000) return "1-3萬";
    if (x.Rent >= 30000 && x.Rent < 50000) return "3-5萬";

    return "5 萬以上";
})
```

Q18 用匿名型別當複合鍵，分組後再 `Where`，相當於 SQL 的 `GROUP BY ... HAVING`：

```csharp csharp
var data20 = data.GroupBy(x => new
{
    x.LocationDistrict,
    x.Type
}).Select(x => new
{
    LocationDistrict = x.Key.LocationDistrict,
    Type = x.Key.Type,
    AverageRent = x.Average(y => y.Rent)
}).Where(y => y.AverageRent > 20000);
```

匿名型別可以當鍵，是因為編譯器會幫它產生依所有屬性比較的 `Equals` 和 `GetHashCode`。

## 5. 每組挑出一筆

Q7、Q11、Q20 都是「每組找一筆代表」。.NET Framework 4.8 沒有 .NET 6 才加入的 `MaxBy`、`MinBy`，所以要嘛先算最大值再找出那一筆（Q7），要嘛排序後取第一筆（Q11）：

```csharp csharp
var minHouse = y.OrderBy(x => x.SizePing).First();
```

Q20 的想法我覺得不錯：離平均最遠的那一筆，一定是最便宜或最貴的其中一筆，所以只要排序後比較頭尾兩筆，不需要每筆都算偏差：

```csharp csharp
var ordered = x.OrderBy(y => y.Rent).ToList();
var first = ordered[0];
var last = ordered[ordered.Count - 1];

var avg = x.Average(y => y.Rent);
```

## 6. 巢狀查詢、Zip、Aggregate

Q23 在 `ToDictionary` 的值裡再做一次 `GroupBy`，得到「是否短租 → 各類型數量」：

```csharp csharp
var data25 = data
    .GroupBy(x => x.ShortTermRent)
    .ToDictionary(
        g => g.Key,
        g => g.GroupBy(x => x.Type)
              .Select(t => new { Type = t.Key, Count = t.Count() })
    );
```

要注意字典的值是還沒執行的查詢，每次 `foreach` 字典的值時才會真的分組計算。

Q24 的 `Zip` 把兩個序列依位置一對一配對，長度不同時以短的為準。Q28 用 `Aggregate` 把每筆字串用換行串起來，程式註解也寫了另一個選項 `string.Join`。

## 7. 綜合題：Q29、Q30

這兩題把前面的技巧組合起來：分組後在每組裡再排序、再分組、再算比例。Q30 要求「一次 LINQ 查詢完成」，作法是在 `GroupBy` 後的 `Select` 裡把每一項指標都算好，放進同一個匿名型別。

# 小結

30 題寫下來，最大的收穫是把 `GroupBy` 用熟了：分組鍵可以是欄位、`bool`、Lambda 算出的區間、匿名型別複合鍵，分組後的每一組又是一個可以繼續查詢的集合。另一個要記住的是延遲執行：查詢存成變數不會執行，每次列舉才跑一次，放進 `Contains`、`All` 這類會被重複呼叫的地方前，先 `ToList()` 或轉成 `HashSet`。

---

- 系列目錄：{% post_link csharp/csharp-course-review 'C# 課程實作總整理' %}
- 上一篇：{% post_link csharp/basics/parallel-processing-net8 '【C# 實作 10】ParallelProcessing_NET8' %}
