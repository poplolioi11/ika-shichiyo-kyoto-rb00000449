# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、20 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。保存原冊左右面、草抄小字、朱墨原句讀、形態不同的館印及可辨的透墨界線。p0006–0007 把同一物理直欄中的上置脈名、下置釋文保存在同欄與分段標記中。保留現有攝影序，另以書面觀察記可能的文脈錯接。

本機古籍 OCR 成功產生 19 幅候選；末幅封底無正向正文，工具未產生候選。全冊依館方 20 幅原圖回看，再核來源雜湊、雙面及欄序。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 20 canvases were inspected against the source images with AI assistance. Local historical OCR generated candidate text for 19 of 20 canvases. It returned no candidates for the final back cover, which has no original writing. Direct visual review and checks of image hashes, sides, and column order cover all 20 canvases.The transcription distinguishes right and left faces, marginal notes, punctuation in red and black, library stamps, and bleed-through. Pulse labels and their definitions on canvases p0006–0007 occupy a single physical column and retain their upper and lower positions. Image order follows the archive; the Notes identify apparent discontinuities in the reading sequence. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00000449) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00000449/manifest.json)
