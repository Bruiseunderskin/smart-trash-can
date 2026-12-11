# Changelog

本檔案記錄所有對讀者有影響的改動。格式依 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
版本號依 [語意化版本](https://semver.org/lang/zh-TW/)。

**規則（見 `docs/agents/commits.md`）**：每個 commit 都要在此檔的 `[Unreleased]` 加一條。
沒有 changelog 條目的 commit 視為未完成，不要 push。

## [Unreleased]

### Changed

- README 的硬件現況對齊 2026-11 改版：S3 節點 GPIO 直出 PWM（無 PCA9685）、4 × TOF050C 以 XSHUT 改址（無 TCA9548A）、S31 ↔ 節點走 ESP-NOW；並補上 2026-12 作品影片已見實機螢幕、遊戲流程與綠豆對話示範（`docs/issue/issue53/acceptance.md` 註明影片只證明可運行、不代替量測 log），量測數字仍待補。AGENTS 屏幕列同步標明示範與未驗部分。

- **模型重訓（四類，issue #67）**：改用新的擷取包絡資料（卡佔畫面 0.45–1.15、每場景珠光反光、手機 ISP、感測器噪聲）後重訓 12 epoch。已知卡、未見場景 4,698 張：float32 4,696/4,698（macro-F1 0.9995）、`wordless_s31.espdl` 4,692/4,698（macro-F1 0.9977）。擷取包絡八個 regime 全部 ≥0.96，`tight_pearl` 0.993；被點名的 B-14 至 B-19、B-22、B-28 在新 `.espdl` 上每個 regime 4/4（B-19 於 `tight` 為 3/4）。舊模型同一批影像 `tight_pearl` 0.711。
- **`wordless_s31.espdl` 量化設定**：`tools/quantize_espdl.py` 加 `--bias-correct`、`--equalization`、`--calib-algorithm`、`--calib-extra`、`--normalise`。交付的 `.espdl` 用 1,200 張 0–1 RGB 校準 ＋ cross-layer equalisation ＋ bias correction；冇這兩項時同一份權重 `tight_pearl` 只有 0.928、`held` 0.934。
- **五類模型（`models/wordless-unknown/`）由新四類模型重新導出**：5,791 張留起場景 float32 5,786（0.9991）、`.espdl` 5,755（macro-F1 0.9939）；空場景 1,093 張拒判 1,090。擷取包絡八個 regime 0.921–0.987，八張被點名卡每 regime 4/4（B-16 於 `tight` 為 3/4）。`tools/add_unknown_row.py` 加 `--unknown-dir`，衍生時唔再需要把 `unknown` 放入四類資料集；`render_none_scenes.py` 產生的空場景改放獨立目錄。

### Removed

- `models/wordless-unknown/metrics.json`：1,500 張平衡測試集的舊量化報告，測試協議同其他量化報告唔一致，已由 `wordless_s31.metrics.json`（5,791 張留起場景）取代。

### Fixed

- **int8 量化與 native 評估餵錯輸入空間**：`tools/quantize_espdl.py` 與 `tools/evaluate_espdl_native.py` 都用 Ultralytics `classify_transforms`，它會在 `/255` 之後再加 ImageNet 正規化；但導出圖由 `Conv` 開始、要的是 0–1 RGB。校準（決定每一層 activation scale）與評分因此都餵了模型從未見過的輸入。新增 `--normalise` 參數，預設 `div255`；修正前後的實測見 `docs/experiments/setb-capture-envelope.md`。
- **模型只在「卡佔畫面 52–78%」的輸入上可靠**：訓練 renderer 由 `0.52–0.78` 改為 `0.45–1.15`（卡可以貼邊、可以出框），並加每場景珠光反光、手機 ISP（銳化／飽和／對比）與 sensor noise。在此之前，同一張卡填滿畫面（小朋友把卡舉到鏡頭前）float32 0.684、int8 0.526，hazardous 以 0.99 信心被判可回收——與隊友回報的「廚餘／藥物／鋁箔／電池 → 可回收」一致。
- `tools/run_setb_matrix.py` 的輸入前處理錯誤：對 `models/wordless-padded/*.onnx` 施加 ImageNet 正規化，但該導出圖已內含正規化，正確輸入是 0–1 RGB。同一批 120 張影像，`div255` 得 1.000、ImageNet 正規化得 0.625。預設改為 `div255`，另加 `--normalise imagenet` 只為重現舊錯；錯誤值＝／＝模型能力。
- `tools/render_card_matrix.py` 在 Kaggle 的 Pillow 上升 `ValueError: bad transparency mask`：`render_card_scenes.render()` 用卡片本身做 alpha mask 貼圖，只接受 RGBA 來源，而本工具傳入 RGB。改為以 RGBA 開啟，並在有 `cards-padded/` 透明 sprite 時優先使用。
- `tools/check_docs.py` 對 `ui/lvgl_ui_project/` 報 28 個「missing README.md」，令 `main` 的 Documentation CI 一直紅。原因是 LVGL Pro Editor 會自動建立 `components/<widget>/`、`screens/`、`.lvgl-flow/`、`.vscode/` 等目錄，逐個要求 README 只是噪音。改為：hidden 目錄（`.vscode`、`.lvgl-flow`）一律不檢查；`ui/lvgl_ui_project/` 列為 tool-managed tree，文件責任在該目錄的 `README.md` 與 `AGENTS.md`。檢查結果由 **28 errors（exit 1）變成 0 errors（exit 0）**。
- `ui/lvgl_ui_project/README.md` 原本是 LVGL Pro 的空白範本（寫「nothing in it yet」），與實際內容不符。改寫為真實專案指引：說明這是**最新一版設計、由 Figma 同步、UI 的 source of truth**，列出各子目錄誰維護、不要手改生成的 C、如何驗證。

### Added

- `.gitignore` 加入 `/video/`：作品介紹影片及 Remotion 專案（約 1.6 GB）是本機交付物，按 `docs/repo-map.md` 以 Release asset 發佈，不入 repo。

- `tools/evaluate_capture_stress.py`：把「實拍擷取」拆成八個可重建的 regime（`nominal`／`tight`／`tight_pearl`／`held`／`isp`／`low_light`／`motion`／`jpeg60`），逐 regime 出每類準確率、最差卡與混淆對，低於門檻即 exit 1。不需要實卡，用 seed 重建；用來阻止「訓練分佈內 1.000、實拍塌陷」再發生。
- `tools/stc_preprocess.py`：模型輸入的唯一來源（center-crop-square → bilinear resize → 0–1 RGB），`run_setb_matrix`、`quantize_espdl`、`evaluate_espdl_native` 共用，杜絕第二個前處理定義。
- `tools/tests/test_stc_preprocess.py`（8 個測試）與 `tools/tests/test_evaluate_capture_stress.py`（13 個測試）：不需 torch／onnxruntime。
- `tools/run_setb_matrix.py`：一鍵跑 issue #67 的 S1 至 S3（矩陣 → ONNX 推論 → `tau`／拒判掃描 → `summary.md`），含 PASS/FAIL 判斷；重依賴（numpy、onnxruntime）以函式內 import，保持可測。
- `notebooks/kaggle-setb-matrix.ipynb` 與 `notebooks/README.md`：Kaggle（CPU、需開 Internet）跑同一條命令，只保留 CSV／JSON 輸出。

- `tools/stc_confusion.py`：判決層工具（純 Python，無 numpy）——softmax、事後先驗校正（logit adjustment）、雙閘拒判（信心＋top-2 邊際）、混淆矩陣、每類 P/R/F1、ECE，附 CLI 與 JSON 輸出。
- `tools/tests/test_stc_confusion.py`：18 個單元測試，覆蓋先驗校正方向、拒判邊界、ECE 與 CLI 端到端。
- `tools/render_card_matrix.py`：S1 場景矩陣產生器（158 卡 × 6 條件），固定條件與 manifest，令失敗可歸因。
- `docs/experiments/setb-confusion-plan.md`：Set B 誤判（廚餘／藥物／鏡片包裝→可回收）的診斷、S1 至 S5 參數與驗收線（issue #67）。

- `.gitattributes`：標記 `firmware/xiaozhi-esp32/**` 為 `linguist-vendored`、`ui/lvgl/generated/**` 為 `linguist-generated`，二進位檔（PDF／zip／ONNX／espdl／字型）標 `binary`，行尾統一 LF。在此之前語言統計把 1,732 個上游檔案算成本專案程式碼。
- `firmware/xiaozhi-esp32/VENDORED.md`：寫明該目錄是上游 Xiaozhi-ESP32 原樣拷入，附「不要當自家碼改」的四條硬規則與為何不用 submodule。
- `docs/repo-map.md`：目錄職責表、五類檔案（原始碼／第三方／資料／生成物／交付物）的處理規則、大小門檻（>2 MB 先分類、>10 MB 不進 git）、永不提交清單，以及四項已知債務與其量測數字。
- `docs/README.md`：導覽表加入 `repo-map.md` 入口。

- `models/wordless-padded/`：158 張卡面（38 印刷 ＋ 120 輔助）、珠光紙 sprite、每張 200 張場景、470 張持牌真實相片與 SHA-256 清單，成為訓練資料唯一來源。
- `firmware/esp32s3/node/`：S3 節點專案。2026-11 硬件改版後為 GPIO 直出舵機 PWM、4 × TOF050C（VL6180X）用 XSHUT 改址、S31 ↔ 節點走 ESP-NOW。
- 加入 300 DPI 試印卡（`docs/cards/300dpi`）：Set A／Set B 正面與共用卡背，卡面與 `cards/` 逐張相同。
- 未見卡（fold 0）量度：同協議重訓（未見過 fold 0 的 34 張卡）4 類 1,066/1,360 = 0.784、5 類 1,085/1,360 = 0.798、5 類 int8 1,066/1,360 = 0.784；shipped 模型的 fold-0 0.9985 只反映「卡見過」，唔係 generalisation。逐圖證據在 `docs/experiments/mixed-card-object/unknown-v1/fold0/`。`unknown` 類亦只有程序生成負面樣本加 1 張未訓練的真實空鏡頭。
- 五類模型 `models/wordless-unknown/`：`model-float32.onnx`、`wordless_s31.espdl`（1,796,240 bytes、w8a8、esp32s31）、`metrics.json`、`labels.txt`、`SHA256SUMS`。5,831 張留起場景：float32 4,736/4,738 卡面正確、空場景 1,092/1,093 拒判（1 張漏放）；int8 圖模擬 4,690/4,738 卡面正確（40 張改判 `unknown`）、空場景 1,093/1,093 拒判。`.espdl` 在 1,500 張平衡測試集 macro-F1 0.9874。
- `tools/add_unknown_row.py`：直接改 ONNX `Gemm`，四個已知 row 與其他 initializer 不動，第五行由凍結特徵的 logistic probe 擬合。整 head 重訓會令真實物件由 240/292 跌到 194/292（舊資料集實測），已放棄。
- `tools/evaluate_cards.py`、`docs/experiments/mixed-card-object/unknown-v1/`（逐圖 CSV、負面檢查、場景 manifest 與重現步驟）。
- 第五類 `unknown`（冇卡）：`contracts/model/classes.json` 升 **v3.0.0**，index 4、`bin` 4（＝`STC_BIN_COUNT`，不開桶）、`abstain: true`；前四類索引與桶位不變（`unknown` 按字母序排在最後）。`contracts/model/preprocess.json` 輸出改 `[1,5]`。
- `firmware/common/stc_vision_map.c/.h`：`STC_MODEL_CLASSES` 4→5，映射表 `{1,2,3,0,STC_BIN_COUNT}`，`labels.txt` 少於五行即 `STC_ERR_CONTRACT`；`test_label_map`／`test_classes_order` 同步至五類。
- `tools/render_card_scenes.py` 加 `render_empty()` 與 `make_surface()`：程序化空枱面／牆／地磚／木紋／布／金屬／垃圾桶內壁，加傾斜、剪切、暗場景、色溫、陰影、眩光、模糊、雜訊、10% 鏡頭被遮。
- `tools/render_none_scenes.py`：生成 `unknown` train／val／holdout 場景，holdout 永不訓練。
- `tools/evaluate_none_scenes.py`：逐圖輸出空鏡頭的預測、信心與 false-accept，並出分組表。
- `tools/evaluate_replay.py`：類別名改讀模型目錄的 `labels.txt`，不再硬編四類。
- `app/stc_app.c`：`stc_snapshot_t` → `stc_ui_payload_t` 映射，`test_app_wiring` 驗 4 個狀態與非法 phase。
- `firmware/esp32s31/bringup/main/t2_camera.c`：esp-video／V4L2 實作（UYVY 640×480、30 幀、fps、`RESULT T2` 行），缺 `esp_video_init.h` 時回 `code=2`。
- `firmware/common/stc_lid_link.c/.h`：傳輸無關的鏈路協定（300 ms ACK 重試 2 次、500 ms 離線判定），傳輸由呼叫者注入；ESP-NOW 實作在 `stc_lid_link_now.c`，附 `test_lid_retry`、`test_node_offline`。
- `docs/integration-runtime.md`：啟動次序、失敗碼對照、CDC 鏈路、電源預算（設計值，標明未測）。
- CI：`firmware.yml` 新增 **Host C tests** job（cmake ＋ ctest），並把 `stc_node` 加入 esp32s3 編譯矩陣。
- `firmware/common/stc_vision_map.c/.h`：模型 index → 桶位固定表 `{1,2,3,0}`，啟動時逐行核對 `labels.txt`，不符回 `STC_ERR_CONTRACT`。
- `firmware/common/stc_preprocess.c` ＋ `stc_preprocess.h`：UYVY→RGB（BT.601）→ 中央正方形裁切 → bilinear 160，附 golden fixture 與 sha256 測試。
- `firmware/common/stc_frame_source.h`、`stc_frame_replay.c`、`stc_frame_esp.c`：幀來源介面；ESP 路徑在 I6 前一律 `STC_ERR_UNSUPPORTED`。
- `firmware/common/stc_mode.c`：六狀態模式閘，回合中 `IN_SET_LONG`／`IN_PLAY` 一律拒絕，CHAT 60 s 閒置自動回 GAME。
- `firmware/common/stc_game.c`：回合狀態機、5 回合計分（+10／−5／floor 0）、abstain 重掃一次、學習頁 6 s。
- `firmware/common/stc_lid.h`、`stc_lid_loopback.c`、`stc_lidmsg.h/.c`：16 bytes CDC 幀（CRC-16/CCITT-FALSE）與 host 回環實作。
- `tools/evaluate_replay.py`：對 `data/field-probe` 逐圖輸出 truth／pred／conf，刻意不印總分。
- `firmware/common/test/`：`test_label_map`、`test_preprocess_golden`、`test_mode_gate`、`test_game`、`test_lid`、`test_e2e` 共 8 個 ctest，全部通過。
- 契約 `stc_ui.h` 升 **v2.0.0**：對齊 `ui/lvgl` 的 `stc_ui_create/apply` 與 action callback 模型，新增 `stc_ui_payload_t`、`stc_ui_state_t`、`stc_ui_action_t`（依 2026-11-08 決定 D1）。
- 契約 `classes.json` 升 **v2.0.0**：類別次序改為模型次序 `food, hazardous, other, recyclable`，`key` 由 `hazard` 改 `hazardous`，加 `class_order_frozen`；桶位 0–3 不變（依決定 D2）。
- 新增 `firmware/common/` 與 `firmware/common/test/`：CMake ＋ ctest，`test_contract_ui`（列舉次序／payload 佈局）與 `test_classes_order`（`classes.json` 對 `models/wordless-padded/labels.txt`）。
- 新增 `tools/tests/test_contract_ui.py`：契約與 `ui/lvgl/include/stc_ui.h` 逐名同序比對。

- 加入混合卡片及實物模型可尋回的訓練、驗證資料與來源清單，並標明缺失和授權限制。

- 補充整合決策地圖、YOLO／ESP-DL 模型交接、測試證據範本、CDC 向量及執行時責任表。

- 補充整機整合介面對照、測試矩陣、I0 清單及硬件驗證交接表。
- 整機整合需求、實施計劃、衝突記錄及驗收清單。

- 由 PR #41 抽出六句粵語台詞（`firmware/assets/voice/`，16 kHz 單聲道 raw PCM）與台詞表，供 GAME 模式播報使用。
- `tools/generate_stc_voice_assets.py`：由 WAV 或 Edge TTS 產生經驗證的 raw PCM，附單元測試；格式不符即報錯。
- `docs/issue25/`：PR #41 的搶救記錄，列明抽了什麼、刻意不抽什麼（自製狀態機與對話畫面），以及未接手的部分。
- 新增實物與模擬卡片混合分類的 int8 實驗記錄，分別列出兩種輸入的主機結果及尚未完成的實機驗證。

- `tools/check_mode_gate.py`：交叉核對 `contracts/stc_mode.h` 與 `docs/mode-gate.md` 的閒置超時與契約版本，
  兩者不一致時 CI 直接失敗（今天發生的 60 s／90 s 混用就是這個檢查要攔的）。
- `docs/agents/workflow.md`：六道閘的工作流程，逐步說明每個錯誤由哪一步攔住。
- `.github/pull_request_template.md`：PR 描述要有對應 issue、沒有改的項目與驗證清單。
- `docs/agents/`：agent 專用文件的入口，收納 commit 規則與 skills 對照表，讓 `AGENTS.md` 保持簡短（漸進式披露）。
- `CHANGELOG.md`：本檔案，由今次開始作為所有改動的單一記錄。
- `AGENTS.md` 第 7 節：工作分支可直接 commit，但每個 commit 必須附 changelog 條目；合併到 `main` 仍須 PR ＋ CI 綠燈。
- `AGENTS.md` 第 8 節：skills 清單與漸進式披露的規則。
- `models/wordless-padded/`：158 張卡面（38 印刷 ＋ 120 輔助）、珠光紙 sprite、每張 200 張場景、470 張持牌真實相片與 SHA-256 清單，成為訓練資料唯一來源；由 `tools/build_wordless_padded.py` 重建。
- `tools/build_wordless_padded.py`：由 `docs/cards/300dpi`、`cards/` 同 `real-photos/` 組出資料集，卡面 hash 逐張核對。
- `tools/fetch_real_photos.py`：收集持牌真實相片（`data/field-captures` 自有 ＋ TrashNet MIT），逐張寫入 `real-photos.csv`。
- `models/wordless-padded/DATA-LICENSES.md`：卡面同真實相片的來源、授權，以及明確停用的資料。
- `tools/rebuild_wordless_cards.py`：新增 `cutout()` 同 `pearl_paper()`——把印刷卡由白紙底裁出，再上珠光紙效果。
- `tools/render_wordless_scenes.py`：新增 `--manifest-out`，逐張場景輸出 card_id、seed 同 SHA-256。
- `docs/ui/figma-vs-lvgl.md`：九個狀態的 Figma／design JSON 與實際 800×480 LVGL framebuffer 逐屏對照、差異排名、未能比對項目。

### Changed

- `tools/render_card_matrix.py`：把兩個條件校回訓練分佈附近——`glare` 改用與訓練同族的橢圓高光（alpha 150–220，訓練為 70–150），`low_light` 由亮度 0.35 改為 0.55–0.65（訓練下限 0.86）；原本的設定等於用超出規格的輸入評分。
- `tools/run_setb_matrix.py`：新增 `--cards-padded` 直通，令矩陣可以用珠光／透明 sprite（訓練分佈）而不是原卡面。
- 混合資料集目錄命名為 `mixed-card-object`；歷史實拍及 probe 保留原路徑並標明用途。

- 重寫專案入口與 agent 指引，更新 YOLO／ESP-DL 路線、整合現況及分類卡圖片連結。

- Documentation CI 的 `guides` job 新增 `python3 tools/check_mode_gate.py`。
- 模式閘契約 v1.1.0：新增 `STC_IN_CHAT_ENTER`（圖鑑「問綠豆」是 CHAT 唯一入口），`SUMMARY` 長按不再能進 CHAT，閒置自動退出維持 60 s，不變量 I1 同步改寫。
- `firmware/esp32s3/node/`：舵機改用 GPIO 直出 PWM（LEDC 50 Hz，腳位可在 menuconfig 改），刪除 PCA9685 驅動。
- `firmware/esp32s3/node/`：4 粒 TOF050C（VL6180X）改用 XSHUT 逐支改址 0x30–0x33，刪除 TCA9548A 驅動。
- `firmware/esp32s3/node/`：S31 ↔ 節點由 USB CDC 改為 **ESP-NOW**（S31 是 host），16 bytes `stc_lidmsg` 幀與 CRC 不變。
- 模型改為珠光紙材質、158 張卡面（38 印刷 ＋ 120 輔助）、每卡 200 張場景 ＋ 470 張持牌真實相片；未見卡準確率由 0.5465 升到 0.739。
- `AGENTS.md` 第 2 節：分清「repo 內追蹤的資料」與「只在本機、已 gitignore 的資料」，並要求開工前讀 `data/README.md`。
- `AGENTS.md` 第 5 節：文件索引由 `docs/INDEX.md` 改為實際存在的 `docs/README.md`。
- 卡片 sprite 改為印刷版面剪影，不再加綠色外框或把圖案放大到內框 78%（舊 `cards-padded` 同印刷卡對不上）。
- 場景背景改用 `data/field-captures` 自拍相，不再用帶水印的商品圖。
- `render_wordless_scenes.py`：`--scene-split` 現在同 `--balance-*-per-class` 一齊生效（之前 scene-split 會靜默忽略班級平衡）。
- 資料集改為每張卡 200 張場景（158 張卡）、再加入 470 張持牌真實相片；場景目錄 `models/wordless-padded/dataset/` 唔再入 git，`dataset.csv` 保留逐張 seed 同 hash。
- Set C 120 張輔助卡面還原：佢係為未見卡泛化而設，之前同無授權商品圖一齊移除係判斷錯誤；`cards.csv` 用 `kind` 分開 `printed` 同 `auxiliary`。
- `tools/check_docs.py`：衍生資產目錄（`models/wordless-padded/{cards,cards-padded,real-photos,dataset}`）唔再要求 README.md，圖文由上一層說明。
- 重新訓練並量化 `models/wordless-padded/wordless_s31.espdl`；`AGENTS.md` 第 2、3 節同步改成新路徑同新數字。

### Removed

- `data/mixed-card-object/`：舊 8,360 張細卡場景、396 張商品圖、158 張卡面清單同 inventory／calibration CSV。
- `models/mixed-card-object/`：舊混合模型與舊無字候選（`mixed_s31.espdl` 等）。

### Fixed

- 新增 `docs/README.md`（文件入口）同 `docs/issue/README.md`，改寫 `docs/planning/README.md` 為 planning 專用索引；
  修好 76 條斷鏈並把指向已刪除資料集的連結改為文字說明。`python3 tools/check_docs.py` 由 81 errors 變成 0。
- `tools/check_mode_gate.py` 改讀 `docs/planning/mode-gate.md`（文件曾移到 planning，檢查器未跟）。

- `AGENTS.md` 原本聲稱 `data/waste4_ei_train`、`data/waste4_ei_test`、`data/garbage265` 在 repo 內，實際上三者被 `.gitignore` 排除，clone 下來的人不會見到。
