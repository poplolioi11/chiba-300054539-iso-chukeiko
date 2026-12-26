# 《醫宗仲景考》（平田篤胤輯考，文政十年序，千葉大學附屬圖書館亥鼻分館，國書 300054539） / Isō chūkeikō — Hirata Atsutane on Zhang Zhongjing and His Writings (prefaces dated 1827)

《醫宗仲景考》是平田篤胤考論張仲景及其著述的日本醫學史文獻。千葉大學亥鼻分館藏本一冊，卷首兩篇序分別署文政十年（1827）二月、九月。正文從《傷寒雜病論》與《金匱要略方論》的關係談起，徵引舊說，考察醫書的作者歸屬和流傳。卷末另有分格書目，可供研究江戶時代的醫學經典閱讀、文獻考證與書籍流通。

一冊 59 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Hirata Atsutane’s Isō chūkeikō examines Zhang Zhongjing and the transmission of writings attributed to him. The single volume at Chiba University opens with two prefaces dated 1827. Hirata starts by comparing the Shanghan zabing lun and the Jingui yaolüe fanglun, then weighs earlier accounts of authorship and transmission. A book list in ruled compartments closes the volume. The transcription supports research on the reception of medical classics and the book trade in Edo Japan.

All 59 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054539-iso-chukeiko/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054539) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054539/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054539-iso-chukeiko)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全書一冊，原圖共 59 幅。先讀右面 R，再讀左面 L，各面由右向左。逐欄本有 1,081 直行。閱讀本收有文字的 004–057 共 54 幅，PDF 每幅一頁，頁首連至原圖。頁邊保留欄號，長欄折行。

| 篇章 | 幅面或起欄 |
|---|---|
| 漢文序 | 004L–007R |
| 和文序 | 007L–011R |
| 正文 | 011L01　醫宗仲景考 |
| 附錄 | 048R01　附錄 |
| 跋 | 049L–051R |
| 著述書目 | 051L–057R |

逐欄本以〔 〕標小字、旁訓與返點。閱讀本略去部分短訓和返點，保留正文假名、漢字、句讀、整欄註和雙行夾註。圓括號標所留小字，｜分隔雙行。〖 〗表暫讀，□ 表未辨。007L–011R、049L–051R 和文草書序跋整段待人工回核。 訓讀標記與小字的原位可查[逐欄本](columns.tsv)與[小字索引](small-text.tsv)。例如 012R10–012L01 的雙行註跨面，013L01 談古音，註內假名亦保留。011L02–04 三欄上、下共用橫題「門人」「同校」，覆核版附於 011L03。011 左面「佚」旁的〔｜〕專記短豎線。

[書目版面](regions.tsv)按 41 格及格內 188 直行分層。compartment 指書目格號，line_in_compartment 從每格右起第 1 行編號。transcription_id 指全幅該面連續編號的直行，與逐欄本相通。例如 051L06 是左面第 3 格第 1 行。整格的區域不重複列作直行。

Read the right side before the left, moving from right to left on each. The index covers all 59 frames. The PDF links each of the 54 frames with transcribed text to its scan. The cursive Japanese preface (007L–011R) and postface (049L–051R) need human review throughout.

The column edition marks small writing with 〔 〕. The reading edition omits selected short glosses and reading-order marks. It retains running kana, kanji, punctuation, full-column notes and paired subcolumns. Parentheses mark retained annotations. The two runs of a paired note are divided by ｜. Tentative readings use 〖 〗 and unread characters use □. See the small-text index for nested glosses. The headings above and below 011L02–04 apply to all three names.

The closing book list has 41 compartments and 188 lines. In regions.tsv, compartment identifies the enclosing box and line_in_compartment numbers its lines from the right. The transcription_id links each line to the column edition.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 8417 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 563 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 545 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054539-iso-chukeiko/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按幅、面、欄保存漢字、假名與可辨句讀，訓點、旁音和雙行小字就近標示，夾註按右列、左列區分。另記蟲損、透字、藏印及後筆。草書連筆難分處保留暫讀或缺字符號。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows frames, sides and columns. It retains kanji, kana and legible punctuation, identifies reading marks and glosses near their base text, and distinguishes the right and left runs of paired notes. Notes record worm damage, show-through, seals and later marks. Uncertain cursive readings and unresolved gaps are marked.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，30104，DIG-CBUL-10132。館目題「医宗仲景考」，正文題「醫宗仲景考」，和文序另作「毉宗仲景考序」。1827 年是序年，未據此推定刊年。第 007 幅左面至 011 幅右面及第 049 幅左面至 051 幅右面的草書應整段回圖複核。未附館方影像。</p><p>Chiba University Library, Inohana Branch, 30104, DIG-CBUL-10132. Source DOI 10.20730/300054539. The catalogue, main heading and Japanese preface use 医, 醫 and 毉 respectively. The date 1827 refers to the prefaces. Publication date remains unconfirmed. The cursive passages in 007L–011R and 049L–051R need human review throughout. Library images are excluded.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《醫宗仲景考》（平田篤胤輯考，文政十年序，千葉大學附屬圖書館亥鼻分館，國書 300054539） / Isō chūkeikō — Hirata Atsutane on Zhang Zhongjing and His Writings (prefaces dated 1827)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054539-iso-chukeiko/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054539-iso-chukeiko/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
