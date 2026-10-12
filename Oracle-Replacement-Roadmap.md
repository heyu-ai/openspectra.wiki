# Oracle Replacement Roadmap

## 最高原則

**讓使用者可以直接安裝 OpenSpectra，取代 oracle spectra。**

Owner：howie；排序原則與佇列確認日期：2026-10-12。
本頁是持續維護的優先佇列，不是要求每次重跑 issue-triage 的完整審計報告，也不是宣告目前已可全面替代。

排序依據：資料不毀損／不靜默漏寫 → 既有 oracle 工作流可用 → CLI／JSON／設定相容 → release 安裝驗收 → 超越 oracle 的改善。

- 不必清空全部 backlog 才能發布或安裝。
- oracle 已有的限制，不自動升格為 OpenSpectra 的替代 blocker。
- 不為了「比 oracle 更好」先新增 CLI 歸屬推論、歷史出處語意辨識或追逐最新上游版本。
- 資料安全、既有 owner 裁決與 OpenSpec authority 仍有效；本優先原則不代替未決架構選擇，也不授權複製危險行為。
- P0 表示替代前優先消除或正式接受的契約差異，不等於現正發生停線事故；P1 是發版／邊界收尾；P2 是替代後改善／上游追蹤。

## 如何使用：不用每次重跑完整 triage

1. **選下一項**：從下表最前面的未完成 issue 開始；先開 issue 讀最新留言、AC、owner 裁決與關聯 PR。若已關閉，將它移到完成紀錄，往下選。
2. **只驗相關範圍**：針對該 issue 核對現在的程式碼、相關規格與必要 repro／oracle probe；不重查整個 backlog。綁定 change 時，tasks.md 仍是完成度依據。
3. **決策未定就保留**：可以準備 probe 與選項，但不把排得高當成實作裁決。某項被決策阻擋，可先做下一個可執行項目，並記明阻擋理由。
4. **完成就增量更新**：依實際驗證與授權關票後，只更新本頁該列、完成紀錄與必要的相依項。PR 合併不自動等於全部 AC 完成。
5. **新 issue 只做差集盤點**：讀新票，判斷是否影響資料安全、oracle 既有工作流、CLI／JSON／設定或安裝；插入適當位置。不重新評估無關的舊票。
6. **需要全面重排的觸發條件**：owner 改目標、oracle／OpenSpec authority 升版、跨模組重大改造、corpus 出現新契約分歧，或準備 W13 總驗收時發現佇列與實際風險不符。這時才對受影響範圍做深度 triage；必要時再全面盤點。

**權責**：Wiki 管排序与入口；GitHub issue 管即時狀態、AC 與討論；規格／owner 決策記錄管行為契約；實際測試與 probe 管完成證據。衝突時不要用舊 Wiki 蓋過最新證據。

**維護方式**：以上為事件觸發的人工／agent 增量更新約定；本頁不會自動同步 issue 狀態，本次沒有安裝排程、hook 或 GitHub Actions。執行者需要在每次處理完成後更新本頁。Wiki 中的排名不授權額外關票、改 label 或改實作。

## 優先佇列

狀態快照：2026-10-12，共 21 張 open issues。點連結查看即時狀態。
#249 是初次盤點後新增的上游 digest，已納入排序；其三項上游採納調查尚未完成。

| 順序 | 檔位 | Issue | 對直接替代的影響／處理邊界 |
|---:|---|---|---|
| 1 | P0 替代優先 | [#179](https://github.com/heyu-ai/openspectra/issues/179) | archive 的 trace 名稱重用、touched 讀取失敗可能使 provenance 靜默失真；先保資料，不先做所有文件 NIT |
| 2 | P0 替代優先 | [#192](https://github.com/heyu-ai/openspectra/issues/192) | oracle 可套用的 RENAMED delta，OpenSpectra archive 不能套用；先裁決相容方式，避免使用者必須重寫既有 delta |
| 3 | P0 替代優先 | [#225](https://github.com/heyu-ai/openspectra/issues/225) | instructions apply 的 null／缺 key 差異直接影響 agent／JSON 消費者；範圍小、契約明確 |
| 4 | P0 替代優先 | [#232](https://github.com/heyu-ai/openspectra/issues/232) | macOS 設 XDG_DATA_HOME 時，替換 binary 可能找不到原本可用的 user schema；先釘解析契約或明確遷移方式 |
| 5 | P0 替代優先 | [#188](https://github.com/heyu-ai/openspectra/issues/188) | archive／validate parser 接受範圍不一致，影響已採納 OpenSpec 格式的完整工作流；核心 parser 修復先於文案收尾 |
| 6 | P1 發版／邊界 | [#189](https://github.com/heyu-ai/openspectra/issues/189) | 優先裁決 flat/nested delta、config 資料保留、task 語意；其餘 EDITOR／legacy／typo 項依 consumer 暴露度處理，不整包阻擋 |
| 7 | P1 發版／邊界 | [#108](https://github.com/heyu-ai/openspectra/issues/108) | 先完成 list/show 的驗收契約裁決；非法名稱錯誤措辭與正確操作流程分開看待，避免為文字差異延後整體替代 |
| 8 | P1 發版／邊界 | [#217](https://github.com/heyu-ai/openspectra/issues/217) | CI umask 競態影響 release 信心；需穩定根因證據與測試隔離，不是靠重跑綠燈 |
| 9 | P1 發版／邊界 | [#111](https://github.com/heyu-ai/openspectra/issues/111) | 關閉 snapshot／回復能力的契約未知；先正式裁決與文件對齊，不因 oracle 的提示文字就新增未證實可用的 unarchive |
| 10 | P1 發版／邊界 | [#221](https://github.com/heyu-ai/openspectra/issues/221) | docs/ 錯根會使狀態分流，但同布局 oracle 也如此，非已證實的替換 regression；針對 D9 新預設評估與明示限制 |
| 11 | P1 發版／邊界 | [#132](https://github.com/heyu-ai/openspectra/issues/132) | 增強 drift 真實 golden replay，降低未來替代回歸；現有分層測試仍有價值，不把快照缺口說成完全無驗證 |
| 12 | P1 發版／邊界 | [#28](https://github.com/heyu-ai/openspectra/issues/28) | Phase 4 收尾追蹤 [#132](https://github.com/heyu-ai/openspectra/issues/132)；同步 [#9](https://github.com/heyu-ai/openspectra/issues/9) 完成即可，不建立第二份同樣的開發工作 |
| 13 | P2 替代後改善 | [#243](https://github.com/heyu-ai/openspectra/issues/243) | 優先限縮到 .tsx 抽取缺陷；CSS／他牌 flags 的分類改善另依 [#11](https://github.com/heyu-ai/openspectra/issues/11) 裁決。未證明是 OSS 相對 oracle 的新增退步，不先於既有流程阻斷 |
| 14 | P2 替代後改善 | [#244](https://github.com/heyu-ai/openspectra/issues/244) | 先核對下游 .started；歷史來源辨識是新增語意，本案未推高 severity，不讓此能力阻塞替代 |
| 15 | P2 替代後改善 | [#185](https://github.com/heyu-ai/openspectra/issues/185) | 非標準 @trace 標點邊界先查 corpus；目前未證實相對 oracle 的新增資料風險。若真實 corpus 證實會丟資料，提升到 P0 |
| 16 | P2 替代後改善 | [#11](https://github.com/heyu-ai/openspectra/issues/11) | 現況 CliFlag 恆 Broken 與 oracle 一致；configurable CLI／新啟發式不是直接替代必需。保留正式裁決需求 |
| 17 | P2 替代後改善 | [#241](https://github.com/heyu-ai/openspectra/issues/241) | 診斷语意與測試強度 follow-up，不是已證實的 runtime／相容性 blocker |
| 18 | P2 上游追蹤 | [#210](https://github.com/heyu-ai/openspectra/issues/210) | 優先補已採納 1.13.2 的記錄；其餘是上游取捨，不把 19 條全部變成新功能需求 |
| 19 | P2 上游追蹤 | [#239](https://github.com/heyu-ai/openspectra/issues/239) | 1.14.0 升級另議，當前先完成 3.0.0 oracle／1.13.2 格式 authority 的替代契約 |
| 20 | P2 上游追蹤 | [#249](https://github.com/heyu-ai/openspectra/issues/249) | 新增 digest 的 1.14.1、agent 規劃／verify custom schema 議題先判適用性；尚非已證實 blocker |
| 21 | P2 替代後改善 | [#29](https://github.com/heyu-ai/openspectra/issues/29) | [#11](https://github.com/heyu-ai/openspectra/issues/11) 與建議文字 UX，屬品質改善 epic；不把超越 oracle 當成可替代的先決條件 |

## 最終出口：W13 安裝總驗收

完成標準不是「關完 issue」，而是使用者安裝後不需改寫既有工作流即可切換。
既有正式契約見 [migration-plan：總目標與驗收條件](https://github.com/heyu-ai/openspectra/blob/main/docs/migration-plan.md)。

| Gate | 必要證據 |
|---|---|
| Release 安裝 | 使用實際發布／候選 release artifact，驗下載、checksum、執行權限、PATH 與實作選擇；debug build 不代替安裝證據 |
| A1 指令完整 | 接受 oracle 3.0.0 的子命令與 flags；feedback 的既定例外保留 |
| A2 Skills 能用 | Embedded skills/templates 的 spectra 呼叫可解析，macOS／Linux 驗證 |
| A3 行為相容 | 在 yibi-mvp、nextrek-cli、yibi-stack 副本驗唯讀輸出；另在獨立 sandbox 驗 new/task/archive/update/park 的寫入結果與資料保留 |
| A4 OpenSpec 相容 | 按已裁決的 OpenSpec 1.13.2 驗規則與 envelope；active 排序比對固定 en-US，archived 為 UTF-16 順序 |
| A5 Linux | Ubuntu CI 與整合測試、Linux musl release 產物 |
| 刻意分歧與回退 | 所有剩餘差異有裁決、allowlist／文件與回退方式；已接受分歧不必歸零，未分類分歧不可隱藏 |

`parity-probe.py` 的唯讀結果不能單獨證明寫入命令正確。安裝驗收需記錄 release tag、commit、artifact checksum、平台、corpus revision、實際命令與結果；不能將舊 commit 的綠燈挪用到新 release。

保留 Spectra.app 作為校準 oracle；「取代」指日常 PATH／實作選擇切換，不是刪除 oracle。實際切換與回退遵守 [migration-plan](https://github.com/heyu-ai/openspectra/blob/main/docs/migration-plan.md) 與 [README](https://github.com/heyu-ai/openspectra/blob/main/README.md) 的既有流程。

## 完成紀錄

| 日期 | Issue | 結果與證據 |
|---|---|---|
| 2026-10-12 | [#227](https://github.com/heyu-ai/openspectra/issues/227) | 已以 completed 關閉：typed missing item envelope、archived 訊息／排序、Unicode collation。乾淨 build 的 CLI 跑 12 個相關情境，rc/stdout/stderr 符合已提交 golden；[完成留言與驗證邊界](https://github.com/heyu-ai/openspectra/issues/227#issuecomment-6121324335) |

關閉 #227 不代表 W13、A1–A5 的整套 release 安裝驗收已完成。

## 證據基準與已知邊界

- 初次程式碼盤點：[`24b972753bde17193f25dc10cf1e0ffaa7cdd44a`](https://github.com/heyu-ai/openspectra/commit/24b972753bde17193f25dc10cf1e0ffaa7cdd44a)，fetch 於 `2026-10-12T05:18:42Z`；之後確認 #227 關閉並納入 #249。
- 權威文件：[migration-plan 的該次快照](https://github.com/heyu-ai/openspectra/blob/24b972753bde17193f25dc10cf1e0ffaa7cdd44a/docs/migration-plan.md)、[RE 文件](https://github.com/heyu-ai/openspectra/tree/24b972753bde17193f25dc10cf1e0ffaa7cdd44a/docs/reverse-engineering)、[regression catalog](https://github.com/heyu-ai/openspectra/blob/24b972753bde17193f25dc10cf1e0ffaa7cdd44a/docs/testing/regression-catalog.md)。
- 初次盤點有 code/doc review、#227 的 12 個 CLI 情境、三個獨立 drift baseline sandbox；沒有全套 CI／mutation 重跑、oracle recapture、Linux／Windows runtime 或下游真實 corpus 總驗收。
- #244 的 baseline 是 `.spectra/changes/<name>.started` SHA，不是 change 建立日期；下游個案 SHA 未取證，不據此宣告分類 regression。
- #217 報告中的歷史 CI failure 成因仍缺穩定重現；競態程式碼前提尚在，不把推論說成已重現。
- #185 若經真實 corpus 證實會丟資料，應提升到 P0；不能因本次排 P2 就永久忽略新證據。

本頁保存已確認的方向與下一步，避免重複整體盤點；不豁免每次實作、關票或 release 前所需的針對性驗證。
