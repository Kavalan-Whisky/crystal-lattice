# 晶體晶格實驗室 Crystal Lattice Lab

單一檔案（`index.html`，無外部相依）的教學互動頁：晶胞、Miller 指數與堆積。

## 功能

- **晶胞檢視器**：SC、BCC、FCC、HCP、鑽石立方、NaCl（岩鹽）、CsCl 七種結構，以自寫透視／正交投影在 canvas 上繪製，可拖曳、滑桿或自動旋轉；原子半徑顯示比例可調。
- **結構數據**：每晶胞原子／式單位數、配位數、硬球原子堆積因子 APF（SC π/6≈0.524、BCC √3π/8≈0.680、FCC/HCP π/(3√2)≈0.740、鑽石 √3π/16≈0.340；離子晶體依常見離子半徑估算）、a 與 r 關係、典型例子（Po、Fe/W、Cu/Al、Mg/Ti、C/Si、NaCl、CsCl）與比較表。
- **密度計算機**：ρ = nM/(N_A a³)（HCP 改用六方晶胞體積、理想 c/a），含 Cu、Fe、Al、Si、NaCl、Mg 預設。
- **Miller 指數工具**：輸入 h k l（含 0 與負數），顯示截距 1/h、1/k、1/l（0 → ∞），以平面與單位立方體求交集多邊形繪圖，並提示約化為最小整數比。

## 近似與限制

硬球理想模型；離子半徑依配位環境而異，APF 僅供比較。範例物質為「典型」結構，實際相態隨溫度／壓力改變。密度忽略缺陷、同位素與熱膨脹。僅供教育用途。

## 測試

`window.__app` 暴露 `STRUCTURES`、`apf`、`density`、`millerIntercepts`、`millerPlanePoints` 等純函數供 jsdom 測試驗證 APF、配位數、密度已知值與 Miller 截距邏輯。
