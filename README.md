file:///C:/Users/qwean/Downloads/gcp_mindmap_100.html[gcp_mindmap_100.html](https://github.com/user-attachments/files/29689827/gcp_mindmap_100.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GCP 常見 100 大問題 — 心智圖</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=JetBrains+Mono:wght@400;700&display=swap');

:root {
  --bg: #0a0e1a;
  --bg2: #0f1628;
  --bg3: #141d35;
  --border: rgba(255,255,255,0.08);
  --text: #e8eaf2;
  --muted: #7a83a8;
  --center-bg: #1a2340;
  --c1: #4a9eff; --c1d: #1a3a6e; --c1l: #a8d4ff;
  --c2: #34c97a; --c2d: #0d3d22; --c2l: #90e8b8;
  --c3: #ff8c42; --c3d: #5a2d0c; --c3l: #ffc89a;
  --c4: #a78bfa; --c4d: #2d1f6e; --c4l: #d4c4ff;
  --c5: #fb7185; --c5d: #5a1220; --c5l: #fda8b5;
  --c6: #fbbf24; --c6d: #5a3a05; --c6l: #fde68a;
  --glow1: rgba(74,158,255,0.15);
  --glow2: rgba(52,201,122,0.15);
  --glow3: rgba(255,140,66,0.15);
  --glow4: rgba(167,139,250,0.15);
  --glow5: rgba(251,113,133,0.15);
  --glow6: rgba(251,191,36,0.15);
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Noto Sans TC', sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  overflow-x: hidden;
}

/* ── HEADER ── */
.header {
  text-align: center;
  padding: 40px 20px 20px;
  position: relative;
}
.header::before {
  content: '';
  position: absolute;
  top: 0; left: 50%;
  transform: translateX(-50%);
  width: 600px; height: 200px;
  background: radial-gradient(ellipse, rgba(74,158,255,0.12) 0%, transparent 70%);
  pointer-events: none;
}
.header h1 {
  font-size: clamp(20px, 4vw, 32px);
  font-weight: 700;
  letter-spacing: -0.5px;
  color: #fff;
}
.header h1 span {
  background: linear-gradient(135deg, var(--c1), var(--c4));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.header p {
  margin-top: 8px;
  font-size: 13px;
  color: var(--muted);
  font-family: 'JetBrains Mono', monospace;
}
.stats {
  display: flex;
  justify-content: center;
  gap: 24px;
  margin-top: 16px;
  flex-wrap: wrap;
}
.stat {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: var(--muted);
  padding: 4px 12px;
  border: 1px solid var(--border);
  border-radius: 20px;
  background: var(--bg2);
}
.stat b { color: var(--c1); }

/* ── SEARCH ── */
.search-wrap {
  display: flex;
  justify-content: center;
  padding: 16px 20px;
}
.search-box {
  display: flex;
  align-items: center;
  gap: 10px;
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: 30px;
  padding: 10px 18px;
  width: 100%;
  max-width: 500px;
  transition: border-color 0.2s;
}
.search-box:focus-within { border-color: var(--c1); }
.search-box svg { color: var(--muted); flex-shrink: 0; }
.search-box input {
  background: none;
  border: none;
  outline: none;
  color: var(--text);
  font-family: 'Noto Sans TC', sans-serif;
  font-size: 14px;
  width: 100%;
}
.search-box input::placeholder { color: var(--muted); }
#search-count {
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  color: var(--muted);
  white-space: nowrap;
}

/* ── MINDMAP GRID ── */
.mindmap {
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px 16px 60px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
@media (max-width: 900px) { .mindmap { grid-template-columns: repeat(2,1fr); } }
@media (max-width: 560px) { .mindmap { grid-template-columns: 1fr; } }

/* ── CATEGORY CARD ── */
.cat {
  border-radius: 16px;
  border: 1px solid var(--border);
  background: var(--bg2);
  overflow: hidden;
  transition: border-color 0.25s, box-shadow 0.25s;
}
.cat:hover { box-shadow: 0 0 30px var(--glow); }
.cat[data-cat="1"] { --accent: var(--c1); --glow: var(--glow1); --deep: var(--c1d); --light: var(--c1l); }
.cat[data-cat="2"] { --accent: var(--c2); --glow: var(--glow2); --deep: var(--c2d); --light: var(--c2l); }
.cat[data-cat="3"] { --accent: var(--c3); --glow: var(--glow3); --deep: var(--c3d); --light: var(--c3l); }
.cat[data-cat="4"] { --accent: var(--c4); --glow: var(--glow4); --deep: var(--c4d); --light: var(--c4l); }
.cat[data-cat="5"] { --accent: var(--c5); --glow: var(--glow5); --deep: var(--c5d); --light: var(--c5l); }
.cat[data-cat="6"] { --accent: var(--c6); --glow: var(--glow6); --deep: var(--c6d); --light: var(--c6l); }

.cat-head {
  padding: 16px 18px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 12px;
  user-select: none;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, var(--deep) 0%, transparent 60%);
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s;
}
.cat.open .cat-head { border-bottom-color: var(--border); }
.cat-icon {
  width: 40px; height: 40px;
  border-radius: 10px;
  background: var(--accent);
  display: flex; align-items: center; justify-content: center;
  font-size: 18px;
  flex-shrink: 0;
  box-shadow: 0 0 16px var(--glow);
}
.cat-info { flex: 1; min-width: 0; }
.cat-title {
  font-size: 14px;
  font-weight: 700;
  color: var(--light);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.cat-meta {
  margin-top: 3px;
  font-size: 11px;
  color: var(--muted);
  font-family: 'JetBrains Mono', monospace;
}
.cat-arrow {
  width: 20px; height: 20px;
  color: var(--muted);
  flex-shrink: 0;
  transition: transform 0.3s;
}
.cat.open .cat-arrow { transform: rotate(180deg); }

/* ── ITEMS ── */
.cat-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s cubic-bezier(0.4,0,0.2,1);
}
.cat.open .cat-body { max-height: 9999px; }
.items-inner { padding: 10px 12px 12px; }

.item {
  border-radius: 10px;
  margin-bottom: 6px;
  border: 1px solid transparent;
  cursor: pointer;
  transition: border-color 0.2s, background 0.2s;
  overflow: hidden;
}
.item:last-child { margin-bottom: 0; }
.item:hover { border-color: var(--accent); background: rgba(255,255,255,0.03); }
.item.highlight { border-color: var(--accent); background: rgba(255,255,255,0.04); }
.item.hidden { display: none; }

.item-q {
  padding: 10px 12px;
  display: flex;
  align-items: flex-start;
  gap: 10px;
}
.item-num {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  color: var(--accent);
  opacity: 0.7;
  flex-shrink: 0;
  margin-top: 2px;
  min-width: 24px;
}
.item-text {
  font-size: 12.5px;
  font-weight: 500;
  color: var(--text);
  line-height: 1.5;
  flex: 1;
}
.item-expand {
  width: 16px; height: 16px;
  flex-shrink: 0;
  color: var(--muted);
  transition: transform 0.25s, color 0.2s;
  margin-top: 2px;
}
.item.open .item-expand { transform: rotate(45deg); color: var(--accent); }

.item-sol {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease;
}
.item.open .item-sol { max-height: 200px; }
.sol-inner {
  padding: 0 12px 12px 46px;
}
.sol-text {
  font-size: 12px;
  color: var(--muted);
  line-height: 1.7;
  padding: 8px 12px;
  border-left: 2px solid var(--accent);
  background: rgba(255,255,255,0.03);
  border-radius: 0 6px 6px 0;
}
.sol-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 8px;
}
.tag {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px;
  padding: 2px 8px;
  border-radius: 12px;
  background: var(--deep);
  color: var(--light);
  border: 1px solid var(--accent);
  opacity: 0.8;
}

/* ── SEARCH HIGHLIGHT ── */
mark {
  background: rgba(251,191,36,0.35);
  color: #fde68a;
  border-radius: 2px;
  padding: 0 1px;
}

/* ── EMPTY ── */
.empty {
  display: none;
  text-align: center;
  padding: 60px 20px;
  color: var(--muted);
  font-size: 14px;
  grid-column: 1/-1;
}
.empty.show { display: block; }

/* ── FOOTER ── */
footer {
  text-align: center;
  padding: 20px;
  font-size: 11px;
  color: var(--muted);
  font-family: 'JetBrains Mono', monospace;
  border-top: 1px solid var(--border);
}
</style>
</head>
<body>

<div class="header">
  <h1>GCP 常見 <span>100</span> 大問題 — 心智圖</h1>
  <p>Google Cloud Platform · 互動式問題解決指南</p>
  <div class="stats">
    <div class="stat"><b>100</b> 個問題</div>
    <div class="stat"><b>6</b> 大分類</div>
    <div class="stat"><b>300+</b> 個解決方案標籤</div>
  </div>
</div>

<div class="search-wrap">
  <div class="search-box">
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
    <input type="text" id="search" placeholder="搜尋問題、服務或關鍵字…" autocomplete="off">
    <span id="search-count"></span>
  </div>
</div>

<div class="mindmap" id="mindmap">
  <!-- JS render -->
</div>
<div class="empty" id="empty">找不到符合的問題，請嘗試其他關鍵字。</div>

<footer>GCP 100 大問題心智圖 · 點擊分類展開 · 點擊問題查看解決方案</footer>

<script>
const DATA = [
  {
    id:1, icon:"⚡", label:"運算", sub:"GCE / GKE / Cloud Run", items:[
      {q:"GCE VM 無法 SSH 連線",sol:"確認防火牆規則允許 tcp:22、使用 IAP TCP tunneling 繞過公網存取；檢查 OS Login 設定",tags:["GCE","SSH","防火牆","IAP"]},
      {q:"GKE Pod 一直 CrashLoopBackOff",sol:"執行 kubectl describe pod 與 kubectl logs 查看原因；常見：OOM、設定錯誤、Liveness 探針過早觸發",tags:["GKE","Pod","kubectl","OOM"]},
      {q:"GKE 節點 NotReady",sol:"查看 kubectl describe node、確認 kubelet 運作正常；檢查節點磁碟/記憶體壓力與網路連線",tags:["GKE","節點","kubelet","診斷"]},
      {q:"Cloud Run 服務回應 500",sol:"查看 Cloud Logging 篩選 severity=ERROR；確認容器監聽正確 PORT 環境變數 (預設 8080)",tags:["CloudRun","Logging","PORT","500"]},
      {q:"Cloud Run 冷啟動延遲高",sol:"設定最小執行個體 min-instances > 0；啟用 CPU always allocated 模式；優化映像大小減少啟動時間",tags:["CloudRun","冷啟動","效能","min-instances"]},
      {q:"GCE 磁碟空間滿了",sol:"擴展 Persistent Disk (線上不停機)；清理舊日誌；使用 Cloud Storage FUSE 掛載外部儲存",tags:["GCE","磁碟","擴展","PD"]},
      {q:"GKE Autopilot Pod 資源請求被拒",sol:"Autopilot 有最小資源限制；調整 requests.cpu/memory 符合最低要求；避免使用特權容器模式",tags:["GKE","Autopilot","資源","requests"]},
      {q:"VM 搶佔式 (Spot) 被終止影響服務",sol:"使用 MIG + Spot 混合 On-demand；設定優雅終止 shutdown script；加入終止通知 shutdown hook 處理",tags:["Spot","HA","MIG","shutdown"]},
      {q:"GKE Ingress 無法取得外部 IP",sol:"確認 BackendConfig 正確；等待 GLB 佈建 (需 2-5 分鐘)；確認 Service type=NodePort 而非 ClusterIP",tags:["GKE","Ingress","GLB","BackendConfig"]},
      {q:"Cloud Functions 執行逾時",sol:"調高 timeout (最大 60 分鐘 Gen2)；將長時任務改用 Cloud Tasks 或 Workflows 拆分步驟執行",tags:["Functions","逾時","CloudTasks","Workflows"]},
      {q:"GCE 執行個體配額不足",sol:"在 IAM & Admin → Quotas 申請提高；選擇不同 Region/Zone；使用 Committed Use 預訂容量",tags:["GCE","配額","Region","CUD"]},
      {q:"GKE 映像拉取失敗 ImagePullBackOff",sol:"確認 Artifact Registry 權限；GKE Service Account 需有 roles/artifactregistry.reader 角色",tags:["GKE","AR","IAM","ImagePull"]},
      {q:"Cloud Run Jobs 執行失敗",sol:"查看 Cloud Logging job execution 日誌；確認 Task 重試次數設定；檢查 VPC Connector 網路",tags:["CloudRun","Jobs","Logging","VPC"]},
      {q:"GKE HPA 未自動擴展",sol:"確認 Metrics Server 已安裝；檢查 HPA 目標指標是否有資料；確認資源 requests 設定正確不為零",tags:["GKE","HPA","MetricsServer","擴展"]},
      {q:"GCE 跨 Region 遷移 VM",sol:"建立 Snapshot → 複製到目標 Region → 從 Snapshot 建立新 Disk + VM；或使用 gcloud compute instances export 工具",tags:["GCE","遷移","Snapshot","Region"]},
      {q:"GKE Workload Identity 設定失敗",sol:"確認 KSA annotation 對應 GSA；GSA 需有 roles/iam.workloadIdentityUser；啟用 Workload Identity Pool",tags:["GKE","WorkloadIdentity","IAM","KSA"]},
      {q:"Cloud Run 無法存取 VPC 資源",sol:"設定 VPC Connector 或 Direct VPC egress；確認 Connector subnet 與目標資源相同 VPC 網路",tags:["CloudRun","VPC","Connector","網路"]},
      {q:"GKE Node Pool 升級後服務中斷",sol:"使用 Surge Upgrade 設定 maxSurge；啟用 PodDisruptionBudget；確認 Pod 反親和性分散 AZ 部署",tags:["GKE","升級","PDB","SurgeUpgrade"]},
    ]
  },
  {
    id:2, icon:"🗄", label:"儲存與資料庫", sub:"GCS / Cloud SQL / Spanner", items:[
      {q:"GCS 物件存取 403 拒絕",sol:"依序檢查：IAM 成員角色 / Bucket Policy / 統一存取控制 (Uniform Bucket-Level Access) / ACL 設定",tags:["GCS","IAM","403","UBLA"]},
      {q:"GCS 上傳大檔案失敗",sol:"使用 Resumable Upload API；搭配 gsutil -m 多執行緒並行；超過 5 TB 需分割上傳",tags:["GCS","上傳","Resumable","gsutil"]},
      {q:"GCS 物件意外刪除",sol:"啟用 Versioning 保留舊版本；設定 Object Retention Policy；使用 Soft Delete 功能 (保留 7 天)",tags:["GCS","版本","SoftDelete","保護"]},
      {q:"GCS 跨 Region 複製延遲",sol:"使用 Dual-region / Multi-region 儲存桶；啟用 Turbo Replication (RPO 15 分鐘 SLA 保證)",tags:["GCS","複寫","Region","TurboReplication"]},
      {q:"GCS 費用異常暴增",sol:"查看 Cloud Billing 報告按 SKU 篩選；確認 Egress 費用來源；使用 Autoclass 自動降階節省費用",tags:["GCS","費用","Autoclass","Egress"]},
      {q:"Firestore 讀寫延遲高",sol:"確認索引已建立 (複合查詢必需)；使用批次操作 batch；避免 Collection Group 查詢過多文件",tags:["Firestore","索引","效能","批次"]},
      {q:"Firestore 配額超限 429",sol:"使用 Firestore 原生模式 (非 Datastore 模式)；實作 Exponential Backoff；考慮 Memorystore 快取熱資料",tags:["Firestore","配額","快取","Backoff"]},
      {q:"Bigtable 讀取效能差",sol:"優化 Row Key 設計避免熱點；增加 Node 數量；使用 Key Visualizer 找出熱點 Row 分佈",tags:["Bigtable","RowKey","效能","KeyVisualizer"]},
      {q:"Cloud SQL 連線數耗盡",sol:"使用 Cloud SQL Auth Proxy + pgBouncer 連線池；設定 max_connections 參數；啟用 IAM Database Auth",tags:["CloudSQL","連線","Proxy","pgBouncer"]},
      {q:"Cloud SQL 高可用備援切換慢",sol:"HA 配置切換約 60 秒；確認應用有 Retry 機制；使用 Cloud SQL PSC 固定私有 IP 避免 DNS 延遲",tags:["CloudSQL","HA","DR","PSC"]},
      {q:"Spanner 寫入效能瓶頸",sol:"避免單調遞增的 Primary Key (熱點)；使用 UUID 或 Bit-reverse；增加 Processing Units 計算資源",tags:["Spanner","寫入","熱點","UUID"]},
      {q:"GCS Lifecycle 規則未執行",sol:"規則通常 24 小時內生效；確認條件設定正確 (age/storageClass)；Versioning 狀態影響 Lifecycle 行為",tags:["GCS","Lifecycle","設定","Versioning"]},
      {q:"Memorystore Redis 連線失敗",sol:"確認 VPC 內部可存取 (僅私有 IP 無公網)；Authorized Network 設定正確；檢查防火牆 tcp:6379",tags:["Memorystore","Redis","VPC","防火牆"]},
      {q:"BigQuery 資料集跨 Region 查詢",sol:"BigQuery 不支援跨 Region 直接查詢；需將資料集複製到相同 Region；使用 Data Transfer Service",tags:["BigQuery","Region","DTS","限制"]},
      {q:"Cloud SQL 備份無法還原",sol:"確認備份在有效期限內；Point-in-time Recovery 需啟用 Binary Log；確認目標執行個體版本相符",tags:["CloudSQL","備份","PITR","還原"]},
      {q:"GCS 靜態網站 HTTPS 設定",sol:"GCS 本身不支援 HTTPS；需搭配 Cloud CDN + Cloud Load Balancing + Google-managed SSL 憑證",tags:["GCS","HTTPS","CDN","SSL"]},
      {q:"Datastore 模式 vs Firestore 原生模式",sol:"新專案建議用 Firestore 原生模式；功能更豐富、支援即時更新；Datastore 模式無法升級至原生模式",tags:["Firestore","Datastore","選擇","遷移"]},
    ]
  },
  {
    id:3, icon:"🌐", label:"網路", sub:"VPC / Load Balancing / DNS", items:[
      {q:"兩個 VPC 無法互通",sol:"建立 VPC Peering (需雙向設定)；確認路由 export/import；注意 Peering 不具傳遞性，多 VPC 需用 Hub-Spoke",tags:["VPC","Peering","路由","傳遞性"]},
      {q:"VM 沒有外網連線能力",sol:"無外部 IP 的 VM 需 Cloud NAT；確認 Cloud NAT 已設定在同 Region 的 Cloud Router",tags:["VPC","NAT","CloudRouter","外網"]},
      {q:"HTTP(S) Load Balancer 502 錯誤",sol:"後端 Health Check 失敗；確認後端 health check 路徑回傳 200；查看後端服務 Cloud Logging 日誌",tags:["GLB","HealthCheck","502","後端"]},
      {q:"Cloud Armor 誤擋正常流量",sol:"將規則改為 preview 模式測試；查看 Cloud Logging 分析誤判來源；加入例外 IP 或調整規則優先序",tags:["CloudArmor","WAF","preview","規則"]},
      {q:"VPN 連線不穩定斷線",sol:"Cloud VPN HA 使用 2 個 tunnel 確保高可用；確認對端 BGP 設定；考慮 Dedicated Interconnect 取代",tags:["VPN","HA","BGP","Interconnect"]},
      {q:"Cloud DNS 解析不更新",sol:"降低 TTL 後再切換 Record；清除本機 DNS 快取；確認 DNS 政策 (Private Zone) 套用到正確 VPC",tags:["CloudDNS","TTL","PrivateZone","快取"]},
      {q:"Private Service Connect 設定失敗",sol:"確認 Service Attachment 已 Accept Consumer 請求；Consumer 端建立 Endpoint；確認 DNS 設定正確",tags:["PSC","PrivateLink","Endpoint","DNS"]},
      {q:"跨 Region 流量費用高",sol:"使用 Cloud CDN 就近服務；啟用 Premium Network Tier；考慮在多 Region 部署服務降低跨域流量",tags:["費用","CDN","PremiumTier","多Region"]},
      {q:"防火牆規則無效不生效",sol:"防火牆依 Priority 排序 (數字越小越優先)；確認 Target tags/SA 設定正確；查看 Firewall Insight 分析",tags:["防火牆","Priority","Tag","FirewallInsight"]},
      {q:"Internal Load Balancer 無法從其他 VPC 存取",sol:"ILB 預設僅同 VPC；需設定 Global Access 或搭配 VPC Peering + Service Directory 跨 VPC 暴露",tags:["ILB","VPC","GlobalAccess","ServiceDirectory"]},
      {q:"Cloud CDN 快取命中率低",sol:"確認 Cache-Control / Vary header 設定正確；使用 Cache Key Policy 移除不必要 query string 參數",tags:["CDN","快取","CacheKey","Headers"]},
      {q:"Shared VPC 權限設定複雜",sol:"Host Project 管理員設定 VPC；Service Project 使用者需 roles/compute.networkUser；用 Org Policy 強制",tags:["SharedVPC","IAM","Host","ServiceProject"]},
      {q:"Network Intelligence Center 如何使用",sol:"Connectivity Tests 驗證路徑可達性；Network Topology 視覺化流量；Firewall Insight 找未使用規則",tags:["NIC","ConnectivityTests","Topology","診斷"]},
      {q:"Cloud Interconnect vs Cloud VPN 選擇",sol:"Interconnect 提供 SLA 保障頻寬、低延遲；VPN 設定快但共享網路；200Mbps 以上建議 Interconnect",tags:["Interconnect","VPN","SLA","選擇"]},
      {q:"VPC Flow Logs 如何分析",sol:"啟用 Flow Logs 後送至 Cloud Logging；使用 BigQuery Log Analytics 查詢；注意 Flow Log 產生費用",tags:["FlowLogs","BigQuery","分析","費用"]},
      {q:"Global vs Regional Load Balancer 選擇",sol:"Global：HTTP(S)、SSL Proxy、TCP Proxy；Regional：Internal TCP/UDP、Internal HTTP(S)；依協定場景選擇",tags:["GLB","RLB","HTTP","TCP"]},
    ]
  },
  {
    id:4, icon:"📊", label:"資料分析", sub:"BigQuery / Dataflow / Pub/Sub", items:[
      {q:"BigQuery 查詢費用過高",sol:"使用 Partitioned + Clustered 表格；只 SELECT 需要的欄位；用 INFORMATION_SCHEMA 分析 Top 費用查詢",tags:["BigQuery","費用","Partition","Cluster"]},
      {q:"BigQuery 查詢超慢",sol:"確認 Partition 過濾條件正確；使用 EXPLAIN 分析執行計畫；考慮 BI Engine 加速儀表板即席查詢",tags:["BigQuery","效能","BIEngine","EXPLAIN"]},
      {q:"BigQuery 批次匯入失敗",sol:"確認 Schema 與資料格式相符；JSON 需每行一筆 (JSONL 格式)；使用 bq load 的 --max_bad_records 容錯",tags:["BigQuery","匯入","Schema","JSONL"]},
      {q:"BigQuery Slot 不足查詢排隊",sol:"購買 BigQuery Reservations (Flex Slots 彈性)；或改用 On-demand 定價；監控 Slot 使用率圖表",tags:["BigQuery","Slot","Reservations","容量"]},
      {q:"Dataflow 管道延遲高",sol:"增加 Worker 數量或啟用 Autoscaling；檢查 Hot Key 問題；使用 Dataflow Metrics 找瓶頸 Stage",tags:["Dataflow","延遲","HotKey","Autoscaling"]},
      {q:"Pub/Sub 訊息積壓增加",sol:"增加 Subscriber 並行度；確認 ack_deadline 設定合理；啟用 Flow Control 避免 OOM 記憶體不足",tags:["PubSub","積壓","ack_deadline","FlowControl"]},
      {q:"Pub/Sub 訊息重複消費",sol:"實作冪等消費邏輯；使用 message_id 去重；考慮 BigQuery Subscription 直接寫入或 Pub/Sub Lite",tags:["PubSub","重複","冪等","message_id"]},
      {q:"Looker Studio 資料更新慢",sol:"啟用 Data Source 快取；使用 BigQuery BI Engine；減少報表中的複雜計算欄位數量",tags:["Looker","快取","BIEngine","效能"]},
      {q:"Cloud Composer DAG 失敗",sol:"查看 Airflow UI 的 Task Logs；常見：相依套件版本衝突、GCS DAG bucket 路徑錯誤、SA 權限不足",tags:["Composer","Airflow","DAG","套件"]},
      {q:"BigQuery 跨專案查詢權限",sol:"來源表格授予查詢方 roles/bigquery.dataViewer；查詢方的 Job 建立在自己專案中計費",tags:["BigQuery","跨專案","IAM","計費"]},
      {q:"Dataproc 叢集啟動失敗",sol:"查看 Cloud Logging dataproc.googleapis.com 日誌；確認 VPC 網路、Service Account 權限、初始化指令碼",tags:["Dataproc","叢集","SA","init-script"]},
      {q:"BigQuery Streaming Insert 費用高",sol:"評估改用 BigQuery Storage Write API (批次模式費用較低)；或 Pub/Sub → Dataflow → BigQuery 管道",tags:["BigQuery","Streaming","StorageWriteAPI","費用"]},
      {q:"Cloud Data Fusion 管道執行失敗",sol:"查看 Pipeline Studio 的 Stage logs；確認 Service Account 權限；檢查 CDAP Plugin 版本相容性",tags:["DataFusion","Pipeline","CDAP","Plugin"]},
      {q:"Vertex AI Pipelines 任務失敗",sol:"查看 Cloud Logging 對應 pipeline run 日誌；確認 Component 輸入輸出型別；SA 需存取 GCS/AR 權限",tags:["VertexAI","Pipeline","MLOps","SA"]},
      {q:"BigQuery 資料集誤刪如何復原",sol:"Table Snapshots 可回溯 7 天；使用 FOR SYSTEM_TIME AS OF 查詢歷史版本；定期 Export 至 GCS 備份",tags:["BigQuery","復原","Snapshot","SYSTEM_TIME"]},
      {q:"Pub/Sub 如何實現有序消費",sol:"使用 Ordering Key 搭配 Pub/Sub Ordering 功能；Subscribe 時需使用單一 Subscription Region Endpoint",tags:["PubSub","順序","OrderingKey","設計"]},
    ]
  },
  {
    id:5, icon:"🔒", label:"安全與 IAM", sub:"IAM / KMS / Security", items:[
      {q:"IAM 權限無效不生效",sol:"IAM 傳遞需幾秒；確認 Policy 綁定正確 Member/Role；查看 Policy Troubleshooter 工具偵錯",tags:["IAM","Policy","Troubleshooter","偵錯"]},
      {q:"Service Account Key 外洩",sol:"立即停用該 Key；輪換所有相關金鑰；查 Cloud Audit Logs 追蹤使用記錄；改用 Workload Identity",tags:["SA","金鑰","外洩","WorkloadIdentity"]},
      {q:"GCS Bucket 意外公開",sol:"啟用 Organization Policy constraints/storage.publicAccessPrevention；Security Command Center 偵測",tags:["GCS","公開","OrgPolicy","SCC"]},
      {q:"Cloud KMS 金鑰刪除後資料無法解密",sol:"KMS 金鑰刪除前有 24 小時寬限期；立即取消排程刪除；Cloud HSM 提供更高安全等級",tags:["KMS","加密","HSM","備份"]},
      {q:"Secret Manager 金鑰輪換設定",sol:"設定 Rotation Schedule 與 Pub/Sub 通知；應用程式訂閱通知後重新載入最新版本秘密",tags:["SecretManager","輪換","Rotation","PubSub"]},
      {q:"Cloud Audit Logs 查不到操作記錄",sol:"Data Access Logs 預設未啟用；需在 IAM & Admin 逐服務啟用；Admin Activity 預設已記錄",tags:["AuditLogs","稽核","DataAccess","啟用"]},
      {q:"Security Command Center 告警雜訊多",sol:"設定 Mute Rules 過濾已知誤判；整合 Pub/Sub → Cloud Functions 自動處理低風險告警",tags:["SCC","MuteRules","告警","自動化"]},
      {q:"Org Policy 阻擋資源建立",sol:"查看錯誤訊息中的 Policy Constraint 名稱；在 Org/Folder/Project 層級尋找衝突 Deny 政策",tags:["OrgPolicy","Constraint","Folder","診斷"]},
      {q:"VPC Service Controls 阻擋合法存取",sol:"先用 Dry Run 模式測試影響；查看 Policy Violation 日誌；將合法來源加入 Access Level",tags:["VPC-SC","DryRun","AccessLevel","診斷"]},
      {q:"Binary Authorization 部署被阻擋",sol:"確認映像已通過 Attestor 簽章；Policy 的 Require Attestation 設定；Global vs Cluster Policy 差異",tags:["BinAuth","Attestor","供應鏈","GKE"]},
      {q:"Cloud Identity vs Google Workspace 選擇",sol:"Cloud Identity 免費版適合純 GCP 管理；Workspace 含協作工具；均支援 SSO/MFA 與 Org 管理",tags:["CloudIdentity","Workspace","SSO","MFA"]},
      {q:"Cross-project IAM 設定最佳實踐",sol:"避免 Project-level 廣泛角色；優先用 Resource-level binding；善用 IAM Deny Policies 明確拒絕",tags:["IAM","跨專案","DenyPolicy","最佳實踐"]},
      {q:"如何達到 ISO 27001 / SOC 2 合規",sol:"使用 Assured Workloads 管制資料位置；啟用 Access Transparency；匯出 Audit Logs 長期保存",tags:["合規","AssuredWorkloads","AccessTransparency","稽核"]},
      {q:"Application Default Credentials 設定錯誤",sol:"本機開發用 gcloud auth application-default login；CI/CD 使用 SA Key 或 Workload Identity Federation",tags:["ADC","認證","WIF","開發"]},
      {q:"Confidential VM 使用場景",sol:"敏感資料處理需記憶體加密；AMD SEV 技術保護執行中資料；Healthcare/Finance 合規場景適用",tags:["ConfidentialVM","SEV","加密","合規"]},
      {q:"如何限制 API 只能從特定網路存取",sol:"使用 VPC Service Controls + Access Levels 設定網路條件；或 API Gateway + Cloud Armor 限制來源 IP",tags:["API","VPC-SC","CloudArmor","限制"]},
      {q:"Identity-Aware Proxy (IAP) 設定失敗",sol:"確認 OAuth 同意畫面已設定完成；後端 SA 需 roles/iap.httpsResourceAccessor；確認 LB Backend 設定",tags:["IAP","OAuth","零信任","Backend"]},
    ]
  },
  {
    id:6, icon:"📈", label:"費用監控與 DevOps", sub:"Billing / Monitoring / CI/CD", items:[
      {q:"GCP 帳單突然暴增",sol:"Cloud Billing 按服務/SKU 篩選分析；設定 Budget Alert 預算告警；啟用 Cost Anomaly Detection 自動偵測",tags:["費用","Billing","Budget","AnomalyDetection"]},
      {q:"Cloud Monitoring 告警一直誤報",sol:"調整 Alerting Policy 的評估視窗與閾值；使用 Forecast 預測型告警；加入靜音視窗 Snooze",tags:["Monitoring","告警","Forecast","Snooze"]},
      {q:"Cloud Logging 日誌查不到",sol:"確認 Log Router 的 Exclusion Filter 未過濾目標日誌；Data Access Log 需另行啟用；確認時區設定",tags:["Logging","ExclusionFilter","Router","診斷"]},
      {q:"Cloud Trace 鏈路追蹤不完整",sol:"確認應用程式 SDK 有傳遞 Trace Header (x-cloud-trace-context)；GKE 需安裝 OpenTelemetry Collector",tags:["Trace","OpenTelemetry","Header","分散式"]},
      {q:"Cloud Deploy 部署失敗",sol:"查看 Cloud Deploy Release/Rollout 日誌；設定 Verify Job 確認健康；啟用 Automation rollback 自動回滾",tags:["CloudDeploy","CI/CD","Rollback","VerifyJob"]},
      {q:"Committed Use Discounts vs Sustained Use",sol:"CUD：1/3 年承諾折扣最高 57%；Sustained Use：自動按月使用量折扣；混合使用最佳化費用效果",tags:["費用","CUD","SUD","折扣"]},
      {q:"Terraform 狀態鎖定衝突",sol:"使用 GCS backend + 鎖定機制避免並行；執行 terraform force-unlock <ID>；查看 GCS .tflock 物件",tags:["Terraform","IaC","GCS","force-unlock"]},
      {q:"Cloud Build 建置失敗",sol:"查看 Build Logs 找具體 Step 錯誤；確認 cloudbuild.yaml 語法正確；SA 需存取 Artifact Registry 權限",tags:["CloudBuild","CI/CD","SA","yaml"]},
      {q:"Artifact Registry 映像掃描漏洞高",sol:"開啟 Vulnerability Scanning；結合 Binary Authorization 阻擋高風險映像部署；設定 SBOM 軟體物料清單",tags:["AR","漏洞","BinAuth","SBOM"]},
      {q:"Error Reporting 未收到錯誤",sol:"確認應用程式使用 Cloud Logging 或 Error Reporting API；GKE 需安裝 Fluent Bit Daemonset 收集日誌",tags:["ErrorReporting","FluentBit","GKE","日誌"]},
      {q:"SLO / SLI 如何用 Cloud Monitoring 實作",sol:"建立 Service 資源、定義 SLI (Request/Window Based)、設定 SLO Alert；整合 Incident 事件管理",tags:["SRE","SLO","SLI","Incident"]},
      {q:"如何估算 GCP 遷移費用",sol:"使用 Google Cloud Pricing Calculator；搭配 Cloud Workload Discovery 分析現有使用量與成本",tags:["遷移","PricingCalculator","評估","費用"]},
      {q:"Workflows vs Cloud Tasks vs Pub/Sub 選擇",sol:"Workflows：有狀態多步驟協調；Cloud Tasks：延遲/排程任務；Pub/Sub：高吞吐量事件驅動架構",tags:["架構","Workflows","CloudTasks","PubSub"]},
      {q:"Config Connector 如何管理 GCP 資源",sol:"以 Kubernetes CRD 聲明 GCP 資源；Config Connector SA 需對應 GCP 資源角色；適合 GitOps 工作流",tags:["ConfigConnector","GitOps","CRD","K8s"]},
      {q:"Cloud Scheduler 任務未觸發",sol:"確認 Cron 語法正確；Time Zone 設定；目標服務 HTTP Endpoint 回傳 2xx；查看 Scheduler 執行日誌",tags:["Scheduler","Cron","TimeZone","診斷"]},
      {q:"多專案環境如何統一監控",sol:"建立 Scoping Project 彙整多專案 Metrics/Logs；使用 Metrics Explorer 跨專案查詢；Log Analytics 分析",tags:["監控","ScopingProject","MetricsExplorer","多專案"]},
    ]
  }
];

function esc(s){ return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

function highlight(text, q){
  if(!q) return esc(text);
  const re = new RegExp('('+q.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+')','gi');
  return esc(text).replace(re, '<mark>$1</mark>');
}

let globalNum = 0;

function build(){
  const mm = document.getElementById('mindmap');
  mm.innerHTML = '';
  globalNum = 0;
  DATA.forEach(cat => {
    const div = document.createElement('div');
    div.className = 'cat';
    div.dataset.cat = cat.id;
    div.dataset.open = '0';

    let itemsHtml = '';
    cat.items.forEach((item, i) => {
      globalNum++;
      item._num = globalNum;
      item._catId = cat.id;
      item._idx = i;
      itemsHtml += `
        <div class="item" id="item-${cat.id}-${i}" data-q="${esc(item.q)}" data-sol="${esc(item.sol)}" data-tags="${esc(item.tags.join(' '))}">
          <div class="item-q" onclick="toggleItem(${cat.id},${i})">
            <span class="item-num">#${String(globalNum).padStart(2,'0')}</span>
            <span class="item-text">${esc(item.q)}</span>
            <svg class="item-expand" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>
          </div>
          <div class="item-sol">
            <div class="sol-inner">
              <div class="sol-text">${esc(item.sol)}</div>
              <div class="sol-tags">${item.tags.map(t=>`<span class="tag">${esc(t)}</span>`).join('')}</div>
            </div>
          </div>
        </div>`;
    });

    div.innerHTML = `
      <div class="cat-head" onclick="toggleCat(${cat.id})">
        <div class="cat-icon">${cat.icon}</div>
        <div class="cat-info">
          <div class="cat-title">${cat.label}</div>
          <div class="cat-meta">${cat.sub} · ${cat.items.length} 個問題</div>
        </div>
        <svg class="cat-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>
      </div>
      <div class="cat-body"><div class="items-inner">${itemsHtml}</div></div>`;
    mm.appendChild(div);
  });
}

function toggleCat(id){
  const el = document.querySelector(`.cat[data-cat="${id}"]`);
  const isOpen = el.classList.contains('open');
  el.classList.toggle('open', !isOpen);
}

function toggleItem(catId, idx){
  const el = document.getElementById(`item-${catId}-${idx}`);
  el.classList.toggle('open');
}

// Search
const searchInput = document.getElementById('search');
const searchCount = document.getElementById('search-count');
const emptyEl = document.getElementById('empty');

searchInput.addEventListener('input', function(){
  const q = this.value.trim().toLowerCase();
  let total = 0, visible = 0;

  document.querySelectorAll('.cat').forEach(catEl => {
    const catId = catEl.dataset.cat;
    let catVisible = 0;
    catEl.querySelectorAll('.item').forEach(item => {
      total++;
      const text = (item.dataset.q + ' ' + item.dataset.sol + ' ' + item.dataset.tags).toLowerCase();
      const show = !q || text.includes(q);
      item.classList.toggle('hidden', !show);
      item.classList.toggle('highlight', !!q && show);
      if(show){
        catVisible++;
        visible++;
        // highlight text
        const itemText = item.querySelector('.item-text');
        const solText = item.querySelector('.sol-text');
        const origQ = item.dataset.q;
        const origSol = item.dataset.sol;
        itemText.innerHTML = q ? highlight(origQ, q) : esc(origQ);
        solText.innerHTML = q ? highlight(origSol, q) : esc(origSol);
      }
    });
    if(q) catEl.classList.toggle('open', catVisible > 0);
  });

  emptyEl.classList.toggle('show', visible === 0 && !!q);
  searchCount.textContent = q ? `${visible} / ${total}` : '';
});

build();

// expand all on load with stagger
setTimeout(() => {
  document.querySelectorAll('.cat').forEach((c,i) => {
    setTimeout(() => c.classList.add('open'), i * 80);
  });
}, 300);
</script>
</body>
</html>
