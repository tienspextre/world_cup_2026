# CLAUDE.md — World Cup 2026 Tracker

Context kỹ thuật cho Claude tiếp tục code. **Toàn bộ app nằm trong 1 file: `index.html`** (~73KB, HTML+CSS+vanilla JS, không build, không backend, mở trực tiếp bằng trình duyệt). UI tiếng Việt.

## Mục tiêu app
Theo dõi lịch + tỉ số trực tiếp World Cup 2026. Múi giờ chính 🇻🇳 VN (`Asia/Ho_Chi_Minh`), phụ 🇹🇿 Tanzania (`Africa/Dar_es_Salaam`). Tự refresh 5 phút, **75 giây khi có trận sắp/đang đá** (ESPN, kèm **phút thi đấu THẬT**). Hover cờ → **ĐỘI HÌNH RA SÂN thật** (ESPN, từ ~75' trước giờ đấu) hoặc đội hình theo **danh sách đăng ký chính thức**. Có bảng xếp hạng, lọc theo ngày, thẻ chi tiết cầu thủ.

---

## Kiến trúc nguồn dữ liệu (5 nguồn, đều free + CORS)

| Nguồn | Vai trò | Auth | Giới hạn | Hằng số config |
|---|---|---|---|---|
| **ESPN** (`site.api.espn.com`, unofficial-public, CORS `*`) | **Tỉ số LIVE + PHÚT THẬT + NGƯỜI GHI BÀN + THẺ vàng/đỏ** (scoreboard ~23KB, field `competitions[0].details`) + **ĐỘI HÌNH RA SÂN** (summary ~350KB: XI, sơ đồ, dự bị, subbedIn) | không | không key; API không chính thức (không SLA) | `ESPN_SB_URL`, `ESPN_SUM_URL(id)` (league `fifa.world`) |
| **TheSportsDB** | Tỉ số/trạng thái nền (fallback khi ESPN lỗi) | key `3` trong URL | thoải mái | `API` (eventsseason id=4429 s=2026) |
| **worldcup2026** (jsDelivr CDN) | **Lịch đầy đủ 104 trận** + sân + bảng | không | file tĩnh | `WC_MATCHES_URL`,`WC_STAD_URL`,`WC_DATA_URL` |
| **openfootball** (jsDelivr CDN) | **Khung cầu thủ CHÍNH**: 48 đội × ~26, **100% số áo** + vị trí (GK/DF/MF/FW) + ngày sinh | không | file tĩnh ~224KB | `OF_SQUADS_URL` (repo `openfootball/worldcup.json`, file `2026/worldcup.squads.json`) |
| **Zafronix** (`api.zafronix.com`) | **Đắp thêm** CLB + bàn WC + đội trưởng + HLV; bảng đấu; hồ sơ cầu thủ | header `X-API-Key` | **250/ngày** | `ZX_KEY`,`ZX_URL` (tournaments/2026), `/players/{name}` |

**Lý do nhiều nguồn:** TheSportsDB free **chỉ nhập ~15 trận đầu** (không đủ 104), không có lineup/phút. Zafronix không có lịch trận, chỉ ~25/48 đội có số áo. → worldcup2026 làm **xương sống lịch**, ESPN **phủ tỉ số + phút thật + đội hình ra sân** (TheSportsDB phủ trước, ESPN ghi đè sau trong `load()`), openfootball làm **khung squad**, Zafronix **đắp metadata** (CLB, bàn WC, (C), HLV) + bảng + hồ sơ. Hợp nhất squad trong `mergeSquads()` → ghi đè `Z_SQUAD`.

> **LỊCH SỬ NGUỒN LINEUP (đọc trước khi định đổi):** Đã GỠ API-Football (free chặn season 2026: `{errors:{plan:"Free plans do not have access to this season"}}`; BALLDONTLIE cần GOAT tier; football-data.org/Sportmonks/TheSportsDB lineup trả phí). Kết luận cũ "không có lineup free 2026" **đã bị phá 6/2026: ESPN summary endpoint có rosters đầy đủ** (starter flag, formation, formationPlace, pos có cánh `CD-L`/`CM-R`/`RM`, subbedIn) — free, CORS `*`, không key. ESPN là API không chính thức → nếu chết thì app **tự fallback về squad openfootball+Zafronix** (popup vẫn hoạt động, chỉ mất badge RA SÂN).

> **ĐÃ NGHIÊN CỨU iSports API (isportsapi.com) — KHÔNG triển khai (6/2026).** iSports **không có WebSocket/push**: kiến trúc của họ là REST polling thuần — endpoint `/sport/football/livescores` (cả ngày GMT) + `livescore-changes` (thay đổi 20s gần nhất), rate-limit 10s/call, khuyến nghị 1 call/phút. Live data thuộc gói **trả phí** (promo ~$49/tháng, chỉ có trial ngắn), thiết kế cho backend, không cam kết CORS browser (host `api.isportsapi.com` không phản hồi request thường). Các API có socket thật (AllSportsAPI, Sportmonks…) đều trả phí + cần backend. ⇒ Giữ mô hình poll TheSportsDB 5'; **đừng nghiên cứu lại iSports/websocket free**.

### Ngân sách request
- **ESPN scoreboard** (~23KB): kèm mỗi `load()` 5' + `espnTick` 75s **chỉ khi** có trận trong cửa sổ [KO−15', KO+165'] (`espnActive`). ⚠ Scoreboard mặc định **lật ngày theo giờ Mỹ** — trận đã đá rơi khỏi nó chỉ sau vài giờ (từng gây mất id/tỉ số/scorers trận cũ).
- **ESPN scoreboard RANGE** (`loadEspnRange`, `?limit=400&dates=20260611-<mai GMT>`): 1 lần/ngày mỗi phiên trong `load()` (chạy TRƯỚC loadEspnLive), ~65KB ngày 2 (lớn dần, ~1MB cuối giải) — phủ `ESPN_EV` đủ MỌI trận đã đá → standings/scorers/thẻ/`_espnId`/prevLineup luôn đúng, không phụ thuộc localStorage cũ.
- **ESPN summary** (~350KB): tải qua `loadLineup` (hover) **và `prefetchLineups` nền** (gọi sau `load()`/`espnTick`, tối đa 2 trận/lượt) — điều kiện: từ KO−80' trở đi hoặc trận đã FT chưa lưu. **MỌI lineup có XI đều lưu localStorage** `eln_<espnId>` (kèm `ts`): FT = vĩnh viễn, đang đá = TTL 3' (làm tươi dấu ↗). Dedup in-flight qua `EL_PENDING`; lỗi mạng trả bản cũ. ⇒ refresh trang KHÔNG cần hover lại: id + lineup hydrate từ localStorage.
- **Zafronix**: `tournaments/2026` cache theo ngày (`lsGet/lsSet` key `zx_2026`) → ~1/ngày. `/players` cache vĩnh viễn (`zpl_<normname>`), gọi khi bấm vào cầu thủ.
- **openfootball**: 1 file CDN, `cache:'force-cache'` (jsDelivr cache nhánh ~12h), tải 1 lần lúc init (`loadOpenfootball`).
- **worldcup2026**: 3 file CDN, tải 1 lần (`loadSchedule` guard `WC_FIX.length`).
- **TheSportsDB**: poll mỗi `REFRESH_MS` (5'). Không key riêng.

---

## Luồng dữ liệu chính

```
init: tickClock + loadGroups() + load() + setInterval(load, 5') + setInterval(espnTick, 75s)
load():
  esP = loadEspnRange() → loadEspnLive()   // ESPN: range cả giải (1/ngày) trước, live ghi đè → ESPN_EV[pairKey]
  live = fetch TheSportsDB           // ~15 trận có tỉ số (nền)
  await loadSchedule()               // WC_FIX = 104 trận từ worldcup2026 (1 lần, cache CDN)
  ALL = mergeSchedule(live)          // phủ tỉ số TheSportsDB lên lịch đầy đủ
  byId = {idEvent: ev}
  await esP; applyEspn()             // ESPN ghi đè: score + strStatus = phút thật/"HT"/"FT" + ev._espnId
  render(); stampTime()
espnTick (75s): if espnActive() → loadEspnLive + applyEspn + render   // chỉ chạy khi có trận ±cửa sổ
load()/espnTick đều kết bằng prefetchLineups() — tải nền lineup (≤2 trận/lượt), lưu LS → khỏi hover
loadGroups(): Promise.all(loadZafronix, loadOpenfootball)
  → GROUPS (ưu tiên Zafronix → suy từ openfootball → loadGroupsFallback worldcup2026)
  → mergeSquads(): Z_SQUAD[team] = khung openfootball (num/pos/age) + đắp Zafronix (club/goals/cap/coach)
hover cờ: showPop → buildProjected (squad) NGAY, rồi maybeLineup → loadLineup(ev._espnId)
  → buildFromEspnXI thay popup nếu ESPN có XI (guard pop.dataset.cur chống race)
```

`ALL` = mảng "event object" chuẩn hoá (shape kiểu TheSportsDB). `render()` lọc theo `FILTER`(status tab) + `DATEF`(ngày) + `QUERY`(search), nhóm theo ngày VN, gọi `matchCard()`.

### Quy đổi múi giờ (cốt lõi)
worldcup2026 cho **giờ địa phương sân** (`MM/DD/YYYY HH:MM`, không UTC). `loadSchedule` dùng `STAD_OFFSET[stadium_id]` (offset cố định hè 2026: Mexico −6, US Central −5, US/Canada Đông −4, Tây −7) và `localToUTC()`:
```
UTC_ms = Date.UTC(y,mo-1,d,hh,mm) - off*3600000   // off âm → cộng giờ
```
Lưu `strTimestamp` (ISO không 'Z'); `parseKO()` tự thêm 'Z'. Hiển thị qua `Intl.DateTimeFormat` + `timeZone`.

---

## Hệ thống đội hình (hover/click cờ → `showPop`)

`showPop(team,el,ev,side)` — ưu tiên từ trên xuống:
0. **ĐỘI HÌNH RA SÂN (ESPN)** — `maybeLineup` async: `loadLineup(ev)` (cần `ev._espnId`, chỉ từ KO−80') → `buildFromEspnXI`. Badge vàng "ĐỘI HÌNH RA SÂN".
0b. **XI TRẬN GẦN NHẤT (ESPN)** — trận CHƯA tới cửa sổ lineup (hoặc lineup trận này chưa công bố) → `prevLineup(team)`: trận đã đá gần nhất của đội **CHỈ trong WC 2026** (quét `ALL`, dùng `fetchLineupById(id,'fifa.world')`). Badge xanh "XI TRẬN GẦN NHẤT" + note "gần nhất: vs X · dd/mm". Sơ đồ đổ vào `PREV_FM[team]` → nhãn ⊕ dưới cờ. Đội chưa đá trận WC nào → null → rơi xuống ①. **YÊU CẦU USER: không lấy giải khác** — nhánh giao hữu `fifa.friendly` (teams/{id}/schedule + map tĩnh ESPN_TEAM_ID) từng chạy được nhưng ĐÃ GỠ; cần thì khôi phục từ lịch sử, đừng tự thêm lại. Xếp chỗ: `genFM(formation)` (ưu tiên `FM` tinh chỉnh, sơ đồ lạ như `4-1-4-1`/`5-3-2` thì sinh động); gom slot thành hàng theo y; cầu thủ sort theo `espnDepth(pos)` (G=0→D=1→DM=2→M=3→AM=4→CF/W=5→**F/ST=6**, chú ý: 3-4-2-1 ESPN ghi hộ công là `CF-R/CF-L`, cắm là `F`) chia vào hàng theo sức chứa, trong hàng sort `espnSide` (tiền tố R/L=±1.5 biên, hậu tố -R/-L=±1), tie-break `formationPlace`. Dự bị = bench, `↗` = đã vào sân (subbedIn).
1. `Z_SQUAD[normName(team)]` (≥11) → `buildFromSquad()`: **squad hợp nhất openfootball+Zafronix** (sau `mergeSquads`), xếp theo sơ đồ `SQ[team].f` (hoặc `squadFormation`), lấp vị trí theo `ROLE_CAT`, người thừa → dự bị. Badge "DANH SÁCH CHÍNH THỨC". Hiện NGAY khi hover, rồi bị thay bằng ⓪ nếu ESPN trả XI (guard `pop.dataset.cur`).
2. Không có squad → `SQ` (đội hình gõ tay, 23 đội) → cuối cùng sơ đồ trống. Badge "DỰ KIẾN".

Khớp tên cầu thủ giữa 2 nguồn trong `mergeSquads`: `normName` chính xác → `nameKeySorted` (token tên sắp a-z, bắt cặp đảo họ/tên "Son Heung-min"↔"Heung-min Son"; khoá trùng trong đội → bỏ). Player object hợp nhất giữ `zname` = đúng chính tả Zafronix để `openPlayerCard`/`loadPlayer` tra `/players/{name}` khớp; `name` hiển thị = openfootball. Tuổi tính bằng `ageAtWC(date_of_birth)` mốc `WC_START` (11/6/2026).

Render sân: `pitchHTML({team,fm,slots,kit,coach,source,subs})`. `slots` = `{x,y,role,name,num,full,pos,age,club,goals,cap}`. `FM[fm]` = toạ độ `[x,y,role]` mỗi sơ đồ (`4-3-3`,`4-2-3-1`,`4-4-2`,`3-5-2`,`3-4-2-1`,`3-4-3`). Số áo màu tương phản (`contrastOn`), badge © (`cap`), tooltip `playerTitle()`, bấm cầu thủ → `openPlayerCard()` (Zafronix `/players` → `renderPlayerCard`). `source`: `'squad'`/`'proj'`.

---

## Hằng số / map dữ liệu (trong `<script>`)
`FM` — toạ độ sơ đồ. `SQ` — đội hình+sơ đồ+HLV gõ tay (23 đội, chỉ fallback). `KITS`/`kitOf` — màu áo. `FLAG`/`flagCode`/`flagUrl` — name→iso (cờ flagcdn). `ROLE_CAT` — role→nhóm vị trí. `NAME_ALIAS`/`normName` — chuẩn hoá tên đội khớp giữa các nguồn (USA↔United States, Czechia↔Czech, Türkiye↔Turkey, Cabo Verde↔Cape Verde, Congo DR↔DR Congo…). `STAD_OFFSET` — sân→UTC offset. `RND_LABEL`/`RND_ORDER` — tên/thứ tự vòng. `FOOT` — chân thuận. `FALLBACK` — lịch nhúng dự phòng. `OF_SQUADS_URL`/`WC_START` — nguồn openfootball + mốc tính tuổi. `FLAGCOLOR`/`teamTint` — **không dùng** (tint đã đổi sang ảnh cờ; có thể xoá).

## State toàn cục
`ALL`, `FILTER`("all"/"live"/"upcoming"/"finished"/"table"), `DATEF`(YYYY-MM-DD|null), `QUERY`, `byId`, `GROUPS`, `ZX{teams,loaded}`, `Z_SQUAD`(hợp nhất sau merge), `OF_SQUAD`(raw openfootball), `WC_TEAM`, `WC_FIX`, `Z_PCACHE`, `ESPN_EV`(pairKey→{hs,as,st,id}), `EL_CACHE`(espnId→lineup, exp=0 là vĩnh viễn). Event được ESPN khớp có thêm `ev._espnId`.

## localStorage keys
`zx_2026`(daily raw Zafronix), `zpl_<normname>`(permanent player profile), `eln_<espnId>`(lineup trích gọn từ `extractLineup` + `ts`; FT = vĩnh viễn, đang đá = stale sau 3' qua `lnExp`), `espn_ids`(permanent map pairKey→espnId — để trận rời khỏi scoreboard ngày hôm sau vẫn có `_espnId` mà mở lineup đã lưu).

## Hàm chính (tham chiếu theo TÊN, không theo số dòng)
- Lịch: `load`, `loadSchedule`, `mergeSchedule`(khớp `pairKey`, xử lý đảo nhà/khách), `labelVi`(placeholder knock-out), `localToUTC`.
- Bảng/squad: `loadZafronix`, `loadOpenfootball`, `mergeSquads`, `nameKeySorted`, `ageAtWC`, `loadGroups`, `loadGroupsFallback`, `computeStandings`(tính LIVE từ kết quả đã merge), `renderStandings`.
- ESPN: `loadEspnLive`+`loadEspnRange`(cả giải, guard `ESPN_RANGE_DAY` 1/ngày)+`ingestSb`(chung)/`applyEspn`(tỉ số+phút thật, đảo nhà/khách, gán `_espnId` kể cả từ `ESPN_IDS` khi trận ngoài scoreboard, hydrate lineup; đổ người ghi bàn vào `strHome/AwayGoalDetails` sẵn có + thẻ vào `ev._cards{h,a}`), `espnGoalsCards`(bóc `details`: scoringPlay/penaltyKick/ownGoal → chuỗi "9' J. Quiñones"; yellowCard/redCard → {mn,nm,r}), `espnStatus`(map state→mã strStatus), `espnTick`+`espnActive`(poll 75s có điều kiện), `fetchLineupById(id,league)`/`loadLineup`(+`EL_PENDING` dedup, lưu LS mọi XI)+`extractLineup`+`hydrateLn`/`lnExp`, `prevLineup`(XI trận gần nhất, CHỈ WC 2026), `prefetchLineups`(tải nền, không cần hover), `buildFromEspnXI(team,side,state,note)`+`espnDepth`+`espnSide`+`genFM`(xếp XI ra sân; state `'prev'` → badge XI TRẬN GẦN NHẤT), `maybeLineup`(popup: bản lưu hiện ngay → làm tươi nền → fallback prevLineup, guard `pop.dataset.cur`), `updateFmLabels`. Thẻ render trong `matchCard` (`.cds`/`.cardic` CSS, KHÔNG dùng emoji 🟨🟥 — xem gotcha #1).
- Render: `render`, `renderDateBar`+`scrollActiveDay`, `matchCard`, `teamBlock`+`teamFormation`(nhãn `⊕ sơ-đồ` dưới tên đội: ESPN cache → squad hợp nhất → SQ; `applyEspn` hydrate `eln_*` từ localStorage và `maybeLineup` cập nhật nhãn tại chỗ), `statusOf`(live/upcoming/finished theo status code + heuristic thời gian).
- Đội hình: `showPop`,`buildProjected`,`buildFromSquad`,`pitchHTML`,`playerTitle`,`jersey`,`shade`,`lum`,`contrastOn`,`squadFormation`,`squadCat`.
- Cầu thủ: `loadPlayer`,`openPlayerCard`,`closePlayerCard`,`renderPlayerCard`.
- Time: `fmt`,`hm`,`dayKey`(**en-CA = ISO**, bắt buộc để sort đúng khi sang tháng 7),`dayLabel`,`parseKO`,`todayVN`.

---

## ⚠ Gotchas (đừng lặp lại lỗi cũ)
1. **Emoji cờ quốc gia KHÔNG hiển thị trên Windows** (ra "VN","TZ"). Luôn dùng `<img class="fi" src="flagcdn...">`. Đừng tái dùng emoji 🇻🇳/🇹🇿/🇨🇦… Emoji khác (⚽📅🔁🔴©) thì OK.
2. `dayKey` phải dùng locale **`en-CA`** (ra `YYYY-MM-DD`) — KHÔNG dùng `vi-VN` (dd/mm/yyyy → sort sai khi qua tháng 7).
3. Đội hình RA SÂN thật: nguồn FREE duy nhất là **ESPN summary** (tìm ra 6/2026 — các nguồn khác đều trả phí: api-sports.io chặn season 2026, BALLDONTLIE GOAT tier, football-data.org/Sportmonks trả phí; **iSports không có WebSocket**, chỉ REST trả phí — đừng nghiên cứu lại). ESPN là API không chính thức: nếu lỗi, app tự rơi về squad openfootball+Zafronix, đừng làm gì thêm.
4. worldcup2026 = giờ **địa phương sân**, phải quy đổi qua `STAD_OFFSET`. TheSportsDB `strTimestamp` đã là UTC. ESPN scoreboard `date` cũng UTC nhưng app KHÔNG dùng giờ ESPN (giữ giờ lịch gốc, chỉ lấy score/status/id).
5. Số áo: openfootball phủ **100% cả 48 đội** (đã verify 1245/1245 cầu thủ) — luôn ưu tiên openfootball. Zafronix chỉ ~25/48 đội có số, chỉ dùng đắp CLB/bàn WC/(C)/HLV. Nếu cả 2 nguồn thiếu → để trống, **đừng bịa số**. Đội chỉ có ở Zafronix (không có trong openfootball) giữ nguyên entry Zafronix.
6. Knock-out: tên đội là placeholder ("Nhất bảng A","Thắng trận N"), cờ `un`. `computeStandings` tự bỏ qua (normName không khớp).
7. Responsive grid: 1 cột mobile, **2 cột ≥760px** (media query). Nền thẻ trận = **ảnh cờ mờ nhòe 2 bên** (`.m-tint`>`.mt-l`/`.mt-r`, blur+mask), KHÔNG phải màu đơn sắc.
8. Phút thi đấu THẬT lấy từ ESPN `displayClock` (đổ vào `strStatus` dạng `"17"`/`"90+8"` — đã strip dấu `'`). TheSportsDB free KHÔNG có phút (chỉ pha `1H`/`HT`/`2H`/`FT`; `strProgress` là Premium — đã test); khi ESPN miss, `liveMinute` ƯỚC LƯỢNG từ giờ khai cuộc. Check "phút dạng số" phải match TOÀN chuỗi `/^\d{1,3}(\+\d{1,2})?'?$/` — vì `"1H"` cũng bắt đầu bằng chữ số (từng gây hiển thị `● 1H'`).
9. ESPN `formationPlace` KHÔNG theo thứ tự hàng (1=GK, 2/3=biên phải/trái, 4..=CB…) — đừng map thẳng vào toạ độ `FM`. Phải xếp qua `espnDepth`+`espnSide` (xem mục Hệ thống đội hình). Sơ đồ ESPN có thể ngoài bộ `FM` (`4-1-4-1`, `5-3-2`…) → `genFM` sinh động, đừng hardcode thêm từng sơ đồ.

## Cách verify (không có build/test runner)
```bash
node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8');
const js=[...h.matchAll(/<script>([\s\S]*?)<\/script>/g)].pop()[1];
new (require('vm').Script)(js.replace(/\?\?/g,'||'));console.log('OK '+(h.length/1024).toFixed(1)+'KB')"
```
⚠ Node trên máy này là **v12** — không parse được `??` (nullish coalescing, có trong `matchCard`). Phải `replace(/\?\?/g,'||')` TRƯỚC khi `vm.Script` (chỉ để parse-check; trình duyệt đích chạy `??` bình thường). Đừng dùng `?.` trong code mới nếu muốn test được bằng node v12, hoặc chấp nhận replace tương tự.

Test logic sâu hơn: `pull` hàm bằng regex `js.match(/function X[\s\S]*?\n\}/)` rồi chạy trong `vm.createContext` với stub `fetch`/`localStorage` (xem các test trước trong lịch sử chat). Fetch dữ liệu thật bằng `curl` (Zafronix/TheSportsDB/jsDelivr đều reachable; lưu ý mạng công ty có proxy MITM — `curl` tới API lạ có thể fail SSL dù browser chạy được). Lưu ý hàm 1 dòng (vd `afSig` cũ) làm regex `\n\}` cắt lố — pull theo khối lớn hoặc theo dòng; và `indexOf('async function loadGroups')` sẽ khớp nhầm `loadGroupsFallback` — dùng marker có `(){`.

## Khi mở rộng
- Thêm field cầu thủ: sửa mapping trong `loadOpenfootball` (khung) / `loadZafronix` (đắp) + hợp nhất trong `mergeSquads` + hiển thị `playerTitle`/`renderPlayerCard`.
- Thêm sơ đồ: thêm vào `FM` + (tuỳ) `ROLE_CAT`.
- Sửa đội hình gõ tay: object `SQ` (chỉ fallback; squad hợp nhất ưu tiên hơn).
- Đổi nguồn lịch: `loadSchedule`/`mergeSchedule`. Khớp tên đội luôn qua `normName` + `NAME_ALIAS`.
