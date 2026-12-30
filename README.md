<img width="1243" height="689" alt="image" src="https://github.com/user-attachments/assets/831078a8-bd3e-4733-b43c-f01aa3990c7c" />

---

###1. 資料夾結構
請在網頁根目錄XAMPP的htdocs建立一個資料夾 `ocean_php_project`，裡面放入以下檔案

```text
AI-Ocean-Conservation/
│
├── db.php
│   └── 【資料庫連線】
│       負責連接 MySQL 資料庫，
│       讓 PHP 程式可以讀取及儲存監測資料。
│
├── index.php
│   └── 【系統首頁】
│       顯示海洋保育資訊平台首頁，
│       呈現監測資料及相關資訊。
│
├── map.php
│   └── 【GIS 地圖展示】
│       使用地圖呈現海洋監測位置，
│       讓使用者查看各地監測紀錄。
│
├── README.txt
│   └── 【專案說明文件】
│       說明專案用途、系統架構、
│       安裝方式及操作方法。
│
├── schema.sql
│   └── 【資料庫結構設定】
│       建立 MySQL 資料表及欄位，
│       作為系統資料儲存的基礎。
│
└── search.php
    └── 【資料搜尋功能】
        依照地點或監測類型，
        查詢海洋監測相關紀錄。
```
---
        
### 2. 資料庫連線 (`db.php`)

請依您的本機環境調整帳號密碼（XAMPP 預設帳號為 `root`，密碼為空字串 `''`）：
```
<?php
$host = "localhost";
$dbname = "ocean_db";
$username = "root";
$password = ""; // 請依自己的 MySQL 設定修改

$dsn = "mysql:host={$host};dbname={$dbname};charset=utf8mb4";
$options = [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
];

try {
    $pdo = new PDO($dsn, $username, $password, $options);
} catch (PDOException $e) {
    http_response_code(500);
    exit("資料庫連線失敗，請檢查 db.php 設定。");
}
?>
```
---

### 3.系統首頁(`index.php`)
```
<?php
require __DIR__ . "/db.php";

$error = "";
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $location = trim($_POST["location"] ?? "");
    $type = trim($_POST["type"] ?? "");
    $description = trim($_POST["description"] ?? "");
    $latInput = trim($_POST["latitude"] ?? "");
    $lngInput = trim($_POST["longitude"] ?? "");

    $latitude = ($latInput === "") ? null : filter_var($latInput, FILTER_VALIDATE_FLOAT);
    $longitude = ($lngInput === "") ? null : filter_var($lngInput, FILTER_VALIDATE_FLOAT);

    if ($location === "" || $type === "" || $description === "") {
        $error = "地點、監測類型與描述為必填欄位。";
    } elseif (($latInput !== "" && $latitude === false) ||
              ($lngInput !== "" && $longitude === false)) {
        $error = "經緯度必須是有效數字。";
    } elseif (($latitude !== null && ($latitude < -90 || $latitude > 90)) ||
              ($longitude !== null && ($longitude < -180 || $longitude > 180))) {
        $error = "經緯度超出有效範圍。";
    } else {
        $sql = "INSERT INTO observations
                (location, type, description, latitude, longitude)
                VALUES (:location, :type, :description, :latitude, :longitude)";
        $stmt = $pdo->prepare($sql);
        $stmt->execute([
            ":location" => $location,
            ":type" => $type,
            ":description" => $description,
            ":latitude" => $latitude,
            ":longitude" => $longitude
        ]);
        header("Location: index.php?added=1");
        exit;
    }
}

$stmt = $pdo->query("SELECT * FROM observations ORDER BY created_at DESC");
$rows = $stmt->fetchAll();

function h($value) {
    return htmlspecialchars((string)$value, ENT_QUOTES, "UTF-8");
}
?>
<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>海洋保育資訊平台</title>
<style>
body{font-family:Arial,"Microsoft JhengHei",sans-serif;background:#eef5f6;color:#183247;margin:0}
main{max-width:960px;margin:32px auto;padding:24px;background:#fff;border-radius:14px}
h1{color:#075b82}label{display:block;margin:12px 0 5px}
input,select,textarea{width:100%;padding:10px;box-sizing:border-box;border:1px solid #b8cbd2;border-radius:6px}
button{margin-top:14px;padding:10px 20px;background:#087f8c;color:white;border:0;border-radius:6px}
table{width:100%;border-collapse:collapse;margin-top:22px}
th,td{padding:10px;border-bottom:1px solid #d9e5e8;text-align:left}
.notice{color:#087f8c}.error{color:#b42318}
</style>
</head>
<body><main>
<h1>海洋保育資訊平台</h1>
<p>新增並檢視海洋垃圾、水質與珊瑚監測紀錄（教學測試資料）。</p>
<?php if (isset($_GET["added"])): ?><p class="notice">資料新增成功！</p><?php endif; ?>
<?php if ($error): ?><p class="error"><?= h($error) ?></p><?php endif; ?>

<h2>新增監測紀錄</h2>
<form method="post">
<label>調查地點</label><input name="location" required>
<label>監測類型</label>
<select name="type" required>
<option value="海洋垃圾">海洋垃圾</option>
<option value="水質">水質</option>
<option value="珊瑚礁">珊瑚礁</option>
</select>
<label>觀測描述</label><textarea name="description" required></textarea>
<label>緯度（選填）</label><input name="latitude" type="number" step="any" min="-90" max="90">
<label>經度（選填）</label><input name="longitude" type="number" step="any" min="-180" max="180">
<button type="submit">儲存紀錄</button>
</form>

<h2>監測紀錄</h2>
<p><a href="search.php">前往資料搜尋</a>｜<a href="map.php">查看 GIS 地圖</a></p>
<table><thead><tr><th>地點</th><th>類型</th><th>描述</th><th>日期</th></tr></thead><tbody>
<?php foreach ($rows as $row): ?>
<tr><td><?= h($row["location"]) ?></td><td><?= h($row["type"]) ?></td>
<td><?= h($row["description"]) ?></td><td><?= h($row["created_at"]) ?></td></tr>
<?php endforeach; ?>
</tbody></table>
</main></body></html>
```
---

### 4.GIS 地圖 (`map.php`)
```
<?php
require __DIR__ . "/db.php";
$stmt = $pdo->query("SELECT location, type, description, latitude, longitude
                     FROM observations
                     WHERE latitude IS NOT NULL AND longitude IS NOT NULL");
$points = $stmt->fetchAll();
$json = json_encode($points, JSON_UNESCAPED_UNICODE | JSON_HEX_TAG |
                    JSON_HEX_APOS | JSON_HEX_AMP | JSON_HEX_QUOT);
?>
<!doctype html><html lang="zh-Hant"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>海洋監測 GIS 地圖</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<style>body{font-family:Arial,"Microsoft JhengHei";background:#eef5f6;color:#183247}
main{max-width:1000px;margin:24px auto;background:white;padding:20px;border-radius:14px}
#map{height:560px;border-radius:10px}</style></head><body><main>
<h1>海洋監測位置地圖</h1><p>地圖標記來自資料庫中具有經緯度的測試紀錄。</p>
<div id="map"></div><p><a href="index.php">回首頁</a></p></main>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
const points = <?= $json ?>;
const map = L.map("map").setView([22.63, 120.30], 8);
L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
  attribution: "&copy; OpenStreetMap contributors"
}).addTo(map);
points.forEach(p => {
  const popup = document.createElement("div");
  const title = document.createElement("strong");
  title.textContent = p.location;
  const detail = document.createElement("div");
  detail.textContent = p.type + "｜" + p.description;
  popup.append(title, detail);
  L.marker([Number(p.latitude), Number(p.longitude)])
    .addTo(map).bindPopup(popup);
});
if (points.length > 0) {
  const bounds = points.map(p => [Number(p.latitude), Number(p.longitude)]);
  map.fitBounds(bounds, {padding: [25, 25]});
}
</script></body></html>
```
---

### 5.專案文件(README.txt)

說明安裝與使用方式
```
海洋保育資訊平台 PHP 範例
================================

環境需求
- PHP 8.x（啟用 PDO MySQL）
- MySQL 5.7+ 或 MariaDB
- Apache（可使用 XAMPP）
- 可連線至 OpenStreetMap 圖磚服務

安裝步驟
1. 將本資料夾放到 XAMPP 的 htdocs/ocean_php_project。
2. 使用 phpMyAdmin 匯入 schema.sql。
3. 依照本機環境修改 db.php 的資料庫帳號與密碼。
4. 啟動 Apache 與 MySQL。
5. 瀏覽 http://localhost/ocean_php_project/index.php

功能
- 新增海洋垃圾、水質、珊瑚等監測紀錄
- 列出監測紀錄
- 依地點關鍵字及類型搜尋
- Leaflet 地圖顯示具備經緯度的紀錄

注意
- 目前資料為教學測試資料，不代表真實監測結果。
- 正式部署請建立專用資料庫帳號、設定密碼、啟用 HTTPS，
  並加入登入權限、CSRF 防護及更完整的輸入驗證。
```
---

### 6.資料庫設定(schema.sql)
```
CREATE DATABASE IF NOT EXISTS ocean_db
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE ocean_db;

CREATE TABLE IF NOT EXISTS observations (
  id INT AUTO_INCREMENT PRIMARY KEY,
  location VARCHAR(100) NOT NULL,
  type VARCHAR(50) NOT NULL,
  description TEXT NOT NULL,
  latitude DECIMAL(10,7) NULL,
  longitude DECIMAL(10,7) NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO observations
(location, type, description, latitude, longitude)
VALUES
('高雄旗津', '海洋垃圾', '測試資料：發現塑膠瓶與漁網', 22.6149, 120.2670),
('屏東小琉球', '珊瑚礁', '測試資料：珊瑚覆蓋觀察紀錄', 22.3424, 120.3712),
('台南安平', '水質', '測試資料：水溫與濁度採樣', 22.9971, 120.1560);
```
---

### 7.搜尋功能(search.php)
```
<?php
require __DIR__ . "/db.php";
$keyword = trim($_GET["keyword"] ?? "");
$type = trim($_GET["type"] ?? "");

$sql = "SELECT * FROM observations WHERE location LIKE :keyword";
$params = [":keyword" => "%" . $keyword . "%"];
if ($type !== "") {
    $sql .= " AND type = :type";
    $params[":type"] = $type;
}
$sql .= " ORDER BY created_at DESC";
$stmt = $pdo->prepare($sql);
$stmt->execute($params);
$rows = $stmt->fetchAll();

function h($value) {
    return htmlspecialchars((string)$value, ENT_QUOTES, "UTF-8");
}
?>
<!doctype html><html lang="zh-Hant"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>搜尋監測資料</title>
<style>body{font-family:Arial,"Microsoft JhengHei";background:#eef5f6;color:#183247}
main{max-width:900px;margin:30px auto;background:white;padding:24px;border-radius:14px}
input,select{padding:9px;margin:5px}table{width:100%;border-collapse:collapse;margin-top:20px}
td,th{padding:9px;border-bottom:1px solid #d9e5e8;text-align:left}</style></head><body>
<main><h1>海洋監測資料搜尋</h1>
<form method="get">
<input name="keyword" placeholder="輸入地點關鍵字" value="<?= h($keyword) ?>">
<select name="type"><option value="">全部類型</option>
<?php foreach (["海洋垃圾","水質","珊瑚礁"] as $t): ?>
<option value="<?= h($t) ?>" <?= $type === $t ? "selected" : "" ?>><?= h($t) ?></option>
<?php endforeach; ?></select>
<button type="submit">搜尋</button></form>
<p>找到 <?= count($rows) ?> 筆資料</p>
<table><thead><tr><th>地點</th><th>類型</th><th>描述</th><th>日期</th></tr></thead><tbody>
<?php foreach ($rows as $row): ?><tr>
<td><?= h($row["location"]) ?></td><td><?= h($row["type"]) ?></td>
<td><?= h($row["description"]) ?></td><td><?= h($row["created_at"]) ?></td>
</tr><?php endforeach; ?></tbody></table>
<p><a href="index.php">回首頁</a>｜<a href="map.php">查看地圖</a></p></main></body></html>
```
---

### 執行方式

1.確認 XAMPP 的 **Apache** 與 **MySQL** 服務已啟動。
2.確認專案檔案已放置於``C:\xampp\htdocs\ocean_php_project\`。
3.在瀏覽器輸入：http://localhost/ocean_php_project/





