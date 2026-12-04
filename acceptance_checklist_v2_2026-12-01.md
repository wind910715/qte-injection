# 計算機 v2 改版驗收清單（2026-12-01，規格 auto_cavity_spec_2026-12-01.md v2）

## 驗收方式
以瀏覽器開啟本機工作複本 ~/workspace/injection-molding-calculator/index.html，
逐檔上傳 STEP，比對顯示的穴數與產品／流道角色判定。
ground truth 皆為 OCP B-rep 已驗證值。

## 逐檔驗收表（21 檔）

| # | 檔案 | STEP 路徑 | 預期穴數 | 關鍵點 |
|---|---|---|---|---|
| 1 | NLQ K26-025 | injection-review/training/frame-base-mid-nlq/step/frame_base_mid_nlq-3D-PL-260527.stp | 4 | 4 穴相同產品，各 0.4985 cm3 |
| 2 | NLR 027 | injection-review/training/nlr/LCD_BUMPER_TS_OLED_NLR-PL.stp | 1 | 產品 10.5376，流道 7.747（60 實體） |
| 3 | NLR 028 | injection-review/training/nlr/FRAME_LOWER_TS_Normal_NLR-PL.stp | 2 | 1x2，單穴 6.9005 cm3 |
| 4 | NLR 029 | injection-review/training/nlr/LCD_FRAME_LOWER_TS_OLED_NLR-PL.stp | 2 | 1x2，單穴 6.0244 cm3 |
| 5 | NLR 030 | injection-review/training/nlr/BASE_FRAME_REAR&FRONT-NLR-PL.stp | 2（家族） | Rear 4.3682 + Front 3.2332 |
| 6 | NLR 031 | injection-review/training/nlr/frame_base_left&right_nlr-PL.stp | 2（家族） | 產品 3.8287，料頭 3.2286 |
| 7 | NLR 032 | injection-review/training/nlr/frame_base_mid_nlr_pl.stp | 4 | 1x4，產品 4.5285 |
| 8 | 0PE 265 COVER | injection-review/training/products/0pe_3d/lcd_cover_df_0pe_3D#U6599#U5934.stp | 1 | 單一實體 |
| 9 | 0PE 266 COVER | injection-review/training/products/0pe_3d/lcd_cover_dfplus_0pe_3D#U6599#U5934.stp | 1 | 單一實體 |
| 10 | 0PE 267 BEZEL | injection-review/training/products/0pe_3d/lcd_bezel_0pe-3D#U6599#U5934.stp | 1 | 產品 9.6649、流道 29.2335，不得把流道當產品 |
| 11 | 0PE 268 TOP | injection-review/training/products/0pe_3d/TOP_6U_BANTIE_US_DF_0PEE_3D#U6599#U5934.stp | 1 | 16 件熱膠道不得計入穴數 |
| 12 | 0PE 269 TOP | injection-review/training/products/0pe_3d/TOP_BANTIE_US_DF_3D#U6599#U593420261127.stp | 1 | 15 處熱膠道 + 獨立件皆為料頭 |
| 13 | 0PE 270 BASE | injection-review/training/products/0pe_3d/base_6u_0pe_3D#U6599#U5934202611271.stp | 1 | 單一實體 |
| 14 | 0PF TS DF | injection-review/training/0pf/step/LCD_COVER_DF_TS_0PF-TS料头-0804.stp | 1 | 單穴 |
| 15 | 0PF TS DF+ | injection-review/training/0pf/step/0pf_lcd_cover_ts_DFPLUS-PL-0622.stp | 1 | 單穴 |
| 16 | 0PF NTS DF | injection-review/training/0pf/step/lcd_cover_df_nts_0pf_gate-0803.stp | 1 | 單穴 |
| 17 | 0PF NTS DF+ | injection-review/training/0pf/step/lcd_cover_dfplus_nts_0pf_PL_GATE-0622.stp | 1 | 單穴 |
| 18 | 0PF BEZEL | injection-review/training/0pf/step/lcd_bezel_0pf_0618V1_TS250263.stp | 1 | 單穴 |
| 19 | G56 base_omen | injection-review/training/pvr-omen16/step/base_omen_16_0415.stp | 1 | 單穴 |
| 20 | G56 BEZEL | injection-review/training/pvr-omen16/step/BEZEL.stp | 1 | 單穴 |
| 21 | NLV 190 | injection-review/training/nlv/NLV-CAP DECO TOP MID-190反切产品.stp | 1 | 產品 10.234，流道 6.041 |

（路徑前綴皆為 ~/workspace/；排除 271 BASE（檔案損壞）、0PF BASE、TOP_US。）

注意：NLR 027 檔名為排除法對應（其餘五檔皆有 JSON 明確對應；LCD_BUMPER_TS_OLED 的 60 實體體積 7.747 與 027 流道一致），驗收時若穴數／角色不符，優先懷疑對應錯誤而非程式錯誤。

## 另加三項驗收
- A. 幾何手輸欄位已移除或唯讀（inL/inW/inH/inT/inVol/inProj/inCav/inRunnerLen/inRunnerDia/inRunnerCnt/inRunnerVol/inTrapTop/inTrapBot/inTrapH/inFlow/inClamp/inScrew/inMaxP/inMaxShot/inOpenT/inKVisc/inMoldL/inMoldW/inMoldT）。
- B. 無 STEP 時不給算且有「請先上傳 STEP 檔」提示；清除 STEP 後回到此狀態。
- C. 機台／材料／澆口／表面仍為下拉選擇。

## 記錄欄位（每檔）
檔名、預期穴數、實際穴數、通過／失敗、備註（產品體積、流道體積、角色判定是否正確）。

## v6.7.2 體積量測規則（2026-12-02 定案，辯論＋Muse 驗證）
- R1 切網弦高：STEP_PARAMS 固定絕對值 0.1 mm（angular 0.3），不得用 bounding_box_ratio；驗收：267 BEZEL 單一實體碎片產品體積誤差 <1%（實測 +0.04%）、G56 支架 +0.01%。
- R2 組裝檔防呆：全部 mesh 皆空且原始 mesh 數 >50 時報錯，提示改傳「產品＋流道」零件檔；驗收：267 整副組裝檔（913 零件）須報錯，不得算出假體積。
- R3 多產品警告：判為產品的實體 >8 個時只警告不攔阻；警告文案須寫明「真實 12/16 穴小件多穴模可忽略；誤傳總成請改傳零件檔」；驗收：8 穴模（JT260143 4+4、JT260144 1x8）不觸發警告，16 穴模只警告不攔阻。
- R4 檔案大小前置提醒：檔案 >50 MB 時選檔當下即警告可能是整副模具總成（一般產品＋流道檔 ≤43 MB、整副組裝 ≥143 MB），解析完成後面板須保留此提醒；266 子件 44 MB 為已知缺口（仍由 R2 空網格規則攔截）。
- R5 機台庫同步：機台下拉須含 027 詠聯 800T Ø46（theo 347.8）與大昶寶 450T Ø36（theo 202.2／act 184.0）；內嵌筆數 649 組／737 台，與技能庫一致；頁面須印版本戳記（技能 v6.7.2）。
- 弦高誤差公式：精確式 1−sin(2θ)/(2θ)，一階近似 4d/(3R)（R=1.5mm、d=0.1mm 誤差 8.75%）；測試數字「48 穴／617,050 cm³」含 OCP 平鋪重複計數，引用須加註去重約 24 穴／308,000 cm³。
- 澆口下拉須含牛角（horn，2.10 provisional）；針點標示為三板模；使用者確認目前模具皆非三板模（2026-12-02），表面圓形點進膠判 hot。
