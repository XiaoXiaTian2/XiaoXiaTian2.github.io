---
title: C# 課程實作總整理：11 個練習專案的知識地圖
date: 2026-10-18 21:30:00
updated: 2026-12-19 10:30:00
cover: assets/csharp-cover.jpg
categories:
  - C#
tags:
  - C#
  - .NET
  - 學習筆記
  - 設計模式
  - 資料結構
---

這一年在 C# 課程中陸續完成了 11 個練習專案，這篇把它們一次整理起來，從程式碼回頭盤點學到了哪些知識點、還缺哪些。

<!-- more -->

# 專案一覽

依學習順序排列，除了 ParallelProcessing_NET8 是 **.NET 8**，其餘都是 **.NET Framework 4.8** 專案。

| 時間 | 專案 | 類型 | 主題 |
| --- | --- | --- | --- |
| 2025-08 | OrderSystem | WinForms | 點餐系統，多種折扣策略，並串接 Gemini AI 推薦最划算的折扣 |
| 2025-10 | LinkedList | Console | 自己實作 LinkedList、二元搜尋樹、Dictionary 與迭代器 |
| 2025-11 | Rx | Console | 觀察者模式、自製簡易版 Rx（Subject / Subscription） |
| 2025-12 | YoutuberSubcribe | WinForms | 把自製 Rx 套用到「頻道訂閱與通知」情境 |
| 2026-05 | 591RentPractice | Console | 用租屋範例資料練 30 題 LINQ 查詢 |
| 2026-05 | StudentManagement | WPF | 學生資料增刪改，MVVM 搭配 MVP |
| 2026-07 | AccountingApp | WinForms | 記帳本：記錄、圖片、圖表分析，規模最大的綜合專案 |
| 2026-09 | AutoMapper | Console | 用反射與 Expression Tree 自己寫一個 AutoMapper |
| 2026-10 | ParallelProcessing | Console | 千萬筆 CSV 平行讀寫與效能實驗 |
| 2026-11 | CSV | 類別庫 | CSV 讀寫函式庫的最新版：Expression 快取、Span 解析、位移索引，搭配 BenchmarkDotNet 實測 |
| 2026-11 | ParallelProcessing_NET8 | Console | 平行讀寫實驗搬到 .NET 8，改用 `Parallel.ForAsync` 與索引 Seek 讀取 |

# 系列文目錄

每個專案都有一篇獨立的文章，介紹架構與核心知識點（編號是文章撰寫的順序，和上表的學習時間不完全一致）：

1. {% post_link csharp/projects/order-system '【C# 實作 01】OrderSystem：Strategy 折扣引擎與 Gemini Function Calling' %}
2. {% post_link csharp/data-structure/linkedlist '【C# 實作 02】LinkedList：自製串列、二元搜尋樹、Dictionary 與迭代器' %}
3. {% post_link csharp/design-pattern/rx '【C# 實作 03】Rx：從觀察者模式到自製 Subject / Subscription' %}
4. {% post_link csharp/desktop/youtuber-subscribe '【C# 實作 04】YoutuberSubcribe：把自製 Rx 套用到 WinForms' %}
5. {% post_link csharp/desktop/student-management '【C# 實作 05】StudentManagement：WPF 的 MVVM 搭配 MVP' %}
6. {% post_link csharp/projects/accounting-app '【C# 實作 06】AccountingApp：記帳本的 MVP、Repository 與 Builder' %}
7. {% post_link csharp/basics/automapper '【C# 實作 07】AutoMapper：用反射與 Expression Tree 自己寫 Mapper' %}
8. {% post_link csharp/basics/parallel-processing '【C# 實作 08】ParallelProcessing：千萬筆 CSV 平行讀寫實驗' %}
9. {% post_link csharp/basics/csv-library '【C# 實作 09】CSV：編譯 Expression 快取、Span 解析與位移索引的讀寫函式庫' %}
10. {% post_link csharp/basics/parallel-processing-net8 '【C# 實作 10】ParallelProcessing_NET8：Parallel.ForAsync 與索引 Seek 讀取' %}
11. {% post_link csharp/basics/linq-591-rent '【C# 實作 11】591RentPractice：用租屋資料練 LINQ 30 題' %}

# 學習脈絡

```text text
資料結構＋迭代器 → 委派／事件／觀察者 → 自製 Rx → Rx 套用到 WinForms
  → WPF 的 MVVM → 綜合專案（記帳本：MVP＋Repository＋Builder＋AutoMapper 套件）
  → 反射＋Expression Tree（自己寫 AutoMapper）→ 平行處理與效能實驗
  → CSV 函式庫優化（Expression 快取、Span、索引 Seek）→ 搬到 .NET 8 再測一次
（LINQ 30 題是穿插在中間的查詢練習）
```

整體走的是「**先自己造輪子理解原理，再使用現成套件**」的路線：先自己寫 LinkedList、Dictionary，再用內建集合；先在記帳本裡使用 AutoMapper 套件，之後再自己實作一個。

# 知識重點

## 1. 資料結構與迭代器

專案：LinkedList、AutoMapper

- **泛型鏈結串列** `JackList<T>`：Add、Remove、Insert、AddRange、索引子 `this[int]`，用快慢指標偵測環
- **二元搜尋樹**：遞迴插入與刪除（刪除時以右子樹最小值替換），DFS / BFS 走訪（BFS 用 `Queue`）
- **雜湊表** `JackDictionary<TKey, TValue>`：bucket 陣列、鏈結法處理碰撞、負載因子超過 0.72 時擴容兩倍
- **迭代器協定**：自己實作 `IEnumerable` / `IEnumerator`（`MoveNext`、`Current`、`Reset`）
- **集合初始化器的原理**：`new Students { "Leo", "Allen" }` 需要型別實作 `IEnumerable` 並提供 `Add`
- 快速排序，以 Tuple 交換兩個值

```csharp csharp
// 雜湊值取正數再取餘數，決定放進哪個 bucket
int hashCode = key.GetHashCode() & 0x7FFFFFFF;
int index = hashCode % buckets.Length;
```

## 2. 泛型

- 泛型類別與泛型方法、多個型別參數（`Mapper.MapDest<TSource, TDest>`）
- 限制條件：`where T : class, new()`、`where TObeserver : IObeserver, new()`

## 3. 委派、事件與觀察者模式

專案：Rx、YoutuberSubcribe

- `Action<T>` / `Func<T>`、`event EventHandler<T>`、`?.Invoke`
- **運算子多載**：讓 `messenger += action` 可以註冊訂閱者
- 經典觀察者：`ISubject` / `IObserver`，Add / Remove / Notify
- **自製 Rx**：Subject、Observer（OnNext / OnError / OnComplete）、Subscription（Unsubscribe）
- 用 static 的 `MessageHandler` 當全域事件匯流排

```csharp csharp
Subject<string> subject = new Subject<string>();
Subscription<string> subscription = subject.Subscribe(data => Console.WriteLine(data));
subject.Next("1");
subscription.Unsubcribe();
```

## 4. 反射與 Expression Tree

專案：AutoMapper、AccountingApp、OrderSystem、CSV

這是所有專案裡最進階、也最有特色的部分：

- `Type.GetType` + `Activator.CreateInstance`：依命名慣例動態建立 Converter、Strategy、Form
- `PropertyInfo.GetValue` / `SetValue`；以 `BindingFlags.NonPublic` 呼叫 private 方法、讀取 private 欄位
- **解析 `Expression<Func<>>`**：Member、Unary、Binary、MethodCall、New、MemberInit、ListInit，等於寫了一個小型的運算式求值器
- 自訂 Attribute 搭配 `GetCustomAttribute`，自動產生 DataGridView 欄位
- 掃描 Assembly 找出所有子類別，自動註冊成 AI tool 宣告
- **反過來「組」出 Expression 再編譯**：CSV 函式庫把屬性的 getter / setter 編譯成委派並快取，取代每次 `PropertyInfo.SetValue`

```csharp csharp
// 依目標型別分類，組出 Converter 類別名稱後動態建立
PropertyType destPropertyType = destType.GetPropertyType();
string converterClassName = $"AutoMapper.Converters.{destPropertyType}Converter";
AConverter converter = (AConverter)Activator.CreateInstance(Type.GetType(converterClassName));
```

## 5. LINQ 與擴充方法

- `Select`、`Where`、`GroupBy`、`SelectMany`（帶索引）、`ToDictionary`、`Sum`、`FirstOrDefault`
- 591RentPractice 的 30 題：`GroupBy` 用 `bool`、區間、匿名型別當分組鍵，`Skip` / `Take` 分頁，`All` / `Any`、`Distinct`、`Zip`、`Aggregate`
- 記帳分析：多條件篩選（類別之間用 OR、其他欄位用 AND）、動態組合分組 key
- 擴充方法：`Medium<T>`（中位數）、`GetDigitalCount`、`DebounceClick`、WinForms 控制項產生器

## 6. 設計模式與架構

| 模式 | 出現位置 |
| --- | --- |
| Strategy | OrderSystem 的 4 種折扣策略，從 JSON 依類別名稱動態載入；CSV 依標頭狀態挑選 Writer |
| 抽象基底類別、範本方法 | `AStrategy`、`AConverter`、`AExpression`、`ATool<T>` |
| Observer | Rx、YoutuberSubcribe |
| Builder（流暢介面） | AccountingApp 的 `IChartBuilder`，產生折線圖、圓餅圖、堆疊長條圖 |
| Singleton / Registry | `SingletonForm`：快取 Form 實例並切換畫面 |
| Repository | `IRecordRepository`、`IDataRepository` |
| MVP（Contract 寫法） | AccountingApp、StudentManagement 的 `IXxxView` / `IXxxPresenter` |
| MVVM | StudentManagement（WPF） |
| DTO / DAO 分層 | AccountingApp、AutoMapper、StudentManagement |

## 7. 非同步與平行處理

專案：ParallelProcessing、ParallelProcessing_NET8、CSV、OrderSystem、AccountingApp

- `Task.Run`、`Task.WhenAll`，以及改用 `Parallel.For` 搭配 `MaxDegreeOfParallelism` 限制同時處理的批次數
- `lock` 保護共用的寫檔動作，實測加 lock 與不加 lock 的效能差異，並和具名 `Mutex` 比較
- 迴圈變數的閉包陷阱
- 用 `Stopwatch` 做 benchmark、比較不同批次大小
- .NET 8 的 `Parallel.ForAsync`；先建批次位移索引，再 `Seek` 直接跳到每批起點，避免每批都從檔頭讀起
- 用 **BenchmarkDotNet** 比較讀寫寫法（`Split` 加反射 vs `AsSpan` 加編譯委派），連記憶體配置一起量
- WinForms 的 async 事件處理、`System.Threading.Timer` 實作 debounce、`form.Invoke` 切回 UI 執行緒

```csharp csharp
// 批次編號由 Parallel.For 當作參數傳入，不必自己複製迴圈變數
Parallel.For(0, batchCount, new ParallelOptions() { MaxDegreeOfParallelism = 6 }, batchNumber =>
{
    ProcessBatch(batchNumber);
});
```

## 8. UI 開發

- **WinForms**：動態產生控制項、FlowLayoutPanel、DataGridView 自訂欄位（ComboBox、Image）、`DataVisualization.Charting` 圖表、用 `Tag` 關聯控制項
- **WPF**：XAML 的 Style、ControlTemplate、Trigger、`BasedOn`；Binding 與 `RelativeSource AncestorType`；`IValueConverter`；`ICommand` / `RelayCommand<T>`；`INotifyPropertyChanged` 與 Fody 自動通知

## 9. 檔案、資料與外部整合

- File、Directory、Path、FileStream；CSV 讀寫
- 圖片縮放、JPEG 品質壓縮（`EncoderParameter`）
- Newtonsoft.Json 序列化與反序列化（菜單、折扣規則放在 JSON）
- **Gemini API 的 Function Calling**：用 HttpClient 呼叫、宣告 tool、解析 functionCall 回應並轉成要執行的折扣策略
- 用 Windows Credential Manager 保存 API Key，不把金鑰寫死在程式碼裡

## 10. 零散語法點

`[Flags]` 列舉與位元運算、索引子、Tuple 回傳值 `(string, string)`、Pattern Matching（`is int number`）、數字分隔符號 `15_000_000`、字串插值、`?.`、巢狀介面、static class

# 下一步

和業界主流的 C# 課程比較，目前還沒涵蓋：

- **現代 .NET**：目前只有 ParallelProcessing 搬到 .NET 8，其他專案還沒升級；`record` 還沒用過，Nullable Reference Types 雖然在 .NET 8 專案裡開了，也還沒認真練
- **資料庫**：SQL 與 EF Core，取代目前的 CSV 儲存
- **Web 後端**：ASP.NET Core Web API 與 DI 容器
- **單元測試**：替自製資料結構補上測試
