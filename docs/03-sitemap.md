# 網站地圖

共 15 頁，另加 404 頁。其中「帳號設定」用來設定 passkey，這次要做；查看與刪除 passkey 屬於後續擴充。

```mermaid
flowchart LR
  root["跑與山 Runmont"]

  root --> pub["前台<br/>訪客可看"]
  root --> mem["會員<br/>需登入"]
  root --> adm["後台<br/>需管理者"]

  pub --> home["首頁<br/>/"]
  pub --> list["商品列表<br/>/products"]
  list --> detail["商品詳情<br/>/products/:id"]
  pub --> cart["購物車<br/>/cart"]
  pub --> login["登入<br/>/login"]
  pub --> register["註冊<br/>/register"]

  mem --> checkout["結帳<br/>/checkout"]
  mem --> orders["我的訂單<br/>/orders"]
  orders --> order["訂單詳情<br/>/orders/:id"]
  mem --> account["帳號設定<br/>/account"]

  adm --> alogin["後台登入<br/>/admin/login"]
  adm --> aproducts["商品管理<br/>/admin/products"]
  aproducts --> aform["新增／編輯商品<br/>/admin/products/new<br/>/admin/products/:id/edit"]
  adm --> aorders["訂單管理<br/>/admin/orders"]
  aorders --> aorder["訂單詳情<br/>/admin/orders/:id"]
```

## 頁面清單

### 前台

| 頁面 | 路徑 | 用途 |
|---|---|---|
| 首頁 | `/` | 介紹網站，導向商品分類 |
| 商品列表 | `/products` | 瀏覽上架商品，依分類篩選 |
| 商品詳情 | `/products/:id` | 查看說明、價格、庫存，加入購物車 |
| 購物車 | `/cart` | 調整數量、刪除，前往結帳 |
| 登入 | `/login` | 密碼登入、passkey 登入 |
| 註冊 | `/register` | 用 Email 和密碼建立帳號 |

### 會員

| 頁面 | 路徑 | 用途 |
|---|---|---|
| 結帳 | `/checkout` | 填寫收件資料，建立訂單 |
| 我的訂單 | `/orders` | 查看自己的所有訂單 |
| 訂單詳情 | `/orders/:id` | 查看訂單、付款、付款結果、重新付款 |
| 帳號設定 | `/account` | 新增 passkey（查看、刪除為後續擴充） |

### 後台

| 頁面 | 路徑 | 用途 |
|---|---|---|
| 後台登入 | `/admin/login` | 管理者登入 |
| 商品管理 | `/admin/products` | 查看商品、上下架 |
| 新增／編輯商品 | `/admin/products/new`、`/admin/products/:id/edit` | 兩者共用同一個表單頁，可調整庫存 |
| 訂單管理 | `/admin/orders` | 查看所有訂單，依狀態篩選 |
| 訂單詳情 | `/admin/orders/:id` | 查看內容，改為已出貨 |

## 進入頁面的規則

| 情況 | 處理方式 |
|---|---|
| 未登入時進入會員頁面 | 導向 `/login`，登入後回到原本的頁面 |
| 訪客或會員進入後台頁面 | 導向 `/admin/login` |
| 會員查看別人的訂單 | 顯示 404，不透露訂單是否存在 |
| 訪客查看已下架的商品 | 顯示 404 |
| 路徑不存在 | 顯示 404 |

頁面導向只是操作體驗，真正的權限檢查在後端 API。

## 設計決定

- **不另做「購買成功」頁：** 付款後回到訂單詳情，直接顯示結果。使用者重新整理或之後再看，都是同一個頁面。
- **首頁不在使用者故事中：** 課程的電商核心流程從首頁開始，因此加入。
