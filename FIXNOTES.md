# FIXNOTES — v2.1.6l-wc10-f30-rc4

Build: `v2.1.6l-wc10-f30-rc4`  
Status: `Release candidate — pending user validation`  
Cache: `216lwc10f30rc4`  
Source baseline: `v2.1.6l-wc10-f30-rc3`  

## Scope

Connect the app to its Supabase database without changing how the app looks or calculates.

## Implementation notes

- Cloud code lives in app.js (section "F29 Cloud Sync"); no new root files, so the package stays at 17 root files.
- No third-party library: the app calls the Supabase Auth and REST endpoints directly with the project's publishable key. Row level security limits every row to the signed-in owner; anonymous access is denied.
- saveData() schedules a push. Pushes send only rows whose fingerprint changed since the last successful sync, then deletes rows removed locally.
- The original record JSON is sent as raw_json; database triggers fill the readable columns.
- Pull rebuilds state from the cloud rows, keeps local vehicle photos, validates with RGBMDataV3.validateStateV3, then saves locally.
- Session is stored in localStorage key RGBM_CLOUD_SESSION; sync bookkeeping uses RGBM_CLOUD_SYNCED, RGBM_CLOUD_LINKED, RGBM_CLOUD_LAST.
- Email-link tokens are read from the address bar on launch and removed immediately.

## Test evidence

TESTS/test_sync.py runs the app in Chromium against TESTS/mock_supabase.py: 33/33 checks passed (first link, push add/edit/delete, pull from another device, photo retention, deletion pause, offline then reconnect, clear-and-restore, conflicting second device, invite and expired links, no page errors).

## RC2 additions

- Photos: uploaded to Storage at `<user id>/<vehicle id>`; `vehicles.primary_photo_md5` holds the photo fingerprint. RGBM_CLOUD_PHOTOS tracks the last synced local/cloud fingerprints so photos upload once and download only when changed.
- Face ID: a Supabase passkey is registered while signed in. The same passkey signs in (server-verified) and unlocks the app (checked on the phone). The lock hides the screen; it does not encrypt data on the phone.
- Test evidence: TESTS/test_rc2.py — 28/28 checks (photo upload/download/change/removal across two devices, no re-sync loops, Face ID setup, lock on launch and after background, password fallback, Face ID sign-in, removal) plus the RC1 suite rerun on RC2: 33/33.

## F30-RC1 additions

- findGrade(): stand-alone code line /^[A-Z]{1,3}[- ]?(85–94)( [n/n])?$/ → grade; ethanol-free words without an octane take the grade word on the same line (UNL → 87).
- matchName(): brand must match on word boundaries (letters may be split by spaces/punctuation); lines starting ARC/ARQC/AID/TVR/TSI/IAD/TC are skipped. merchantFrom(): skips lines ending in a ZIP and Term/Appr/card-data lines. Fuel: without a matched brand, a guessed merchant is used only if it was printed in large type.
- Test evidence: TESTS/test_f30rc1.py (Ronnie's Circle K 11/8/2026 receipt, Circle K 11/1/2026, QuikTrip 11/5/2026 read through the app), plus earlier suites.

## F29 release

- Identical code to rc26 (app.js differs only in the BUILD id/cacheRevision line); version `v2.1.6l-wc10-f29`, cache `216lwc10f29`. Status: release, accepted baseline.
- Test evidence: full suite re-run against this build (test_rc2 … test_rc26).

## RC26 additions

- focusPlace(): the visible top is measured from #app (pinned to visualViewport.offsetTop by rc25) instead of offsetTop alone, so placement is right whether getBoundingClientRect is page- or visible-area-relative (the rc25 screenshots showed fields left at the keyboard edge, consistent with an offsetTop double count).
- focusPlace(): if the window is scrolled on a non-home screen, scrollTo(0,0) and re-apply the viewport before placing; placement timers unchanged (to 1 s); visualViewport resize/scroll and window scroll re-place while the field stays focused (iOS-driven moves); a finger scroll on the form stops the automatic placement.
- Notes links: linkNotes() renders [Text](https://… | www.… | mailto:…) as a link showing Text; notesPlain() strips the markup for one-line summaries (line("Notes")). Add Link button injected after each Notes textarea (vehNotes, fnotes, mnotes, inotes, efnotes, emnotes, einotes) by a MutationObserver; paste of a bare URL into those fields opens the pop-up. Addresses without a scheme get https://.
- Test evidence: TESTS/test_rc26.py, plus earlier suites.

## RC25 additions

- applyNonHomeViewport(): also sets #app top to visualViewport.offsetTop (inline !important, bottom auto). The non-home shell is position:fixed sized to visualViewport.height; iOS offsets the visual viewport when the keyboard opens, which left the fixed shell above the visible area. Runs on visualViewport resize/scroll (existing listeners). Home screen code path untouched.
- body.kb-open hides the non-home .bottom-nav.
- body.kb-open extra bottom space on .non-home-scroll is now 60 % of the visible height (was 60vh of the whole screen, which pushed the scroll area past the keyboard).
- Test evidence: TESTS/test_rc25.py (simulated visualViewport offset), plus earlier suites.

## RC24 additions

- docListHtml: Delete beside stored pictures only when editable (edit mode); docOpen: Delete Picture only when route.mode is edit; docRemove returns unless route.mode is edit.
- Test evidence: TESTS/test_rc24.py, plus earlier suites.

## RC23 additions

- RGBMReceipt.fuelRepair(lines,total): candidates = 3-decimal numbers (gallons 0.5–60, price 1.2–9.99) plus one-digit OCR swaps (0/6/8/9, 3/8, 5/6/8, 1/7); the pair whose product rounds to the total with the fewest changes wins (confidence Check). Runs only when the exact triple match fails.
- GRADES: REC 90 → 90 + EF; other ethanol-free words (E0, ETH FREE, NON-ETH, NO-ETH, PURE GAS, CLEAR) → EF with grade only from a printed octane.
- docListHtml: Delete button beside stored pictures (view and edit); docOpen always offers Delete Picture; docRemove stamps modifiedAt so the change syncs.
- Test evidence: TESTS/test_rc23.py (Ronnie's QuikTrip receipt 11/5/2026 read through the app; phone misread 11.809 / 4.889 repaired; picture deleted from a saved entry in view mode, phone copy and cloud object removed), plus earlier suites.

## RC22 additions

- secCard(html,key) turns a single `<div class="card…"><h2>Title</h2>…</div>` into `<details class="card sec-card…" data-sec=key>` with the h2 in the summary; open state kept in SEC_OPEN while route.screen stays the same (render() clears it on a screen change).
- maintenanceCards() builds the Offline Mode, App Cache Reset and WC-10 Evidence cards (moved out of settings()); dataScreen() renders them with cloudSettingsCard(). Vehicle Order rows are .order-row boxes inside one card.
- Test evidence: TESTS/test_rc22.py against RC22, plus earlier suites.

## RC21 additions

- RGBMReceipt findGrade(): after the keyword pass, scans lines mentioning pump / gallons / fuel / grade / product for a code of up to 3 letters + 85–94 (pump number removed first), e.g. "B89" → 89, ethanolFree false. Prices like $3.89/Gal and order numbers are not matched.
- Test evidence: TESTS/test_rc21.py (real Circle K receipt from Ronnie, 11/1/2026: date, station, gallons, price, total, grade 89), plus earlier suites.

## RC20 additions

- linkNotes(text): escapes text and wraps URLs (http/https/www.) and email addresses in <a class="notes-link" target="_blank" rel="noopener"> (www. → https://, email → mailto:); trailing punctuation left outside the link; link taps stopPropagation so the vehicle Notes row doesn't toggle. Used by notesViewHtml, roNotesBox (replaces roBox("Notes")) and the Fuel/Maintenance/Insurance view Notes boxes. .notes-text keeps line breaks.
- Test evidence: TESTS/test_rc20.py against RC20, plus earlier suites.

## RC19 additions

- Vehicle field `notes` (string) saved by saveVehicle from #vehNotes (textarea.grow-notes, rows=1). Global focusin/input/focusout handlers grow it to scrollHeight (max 60 % of the visible height) while focused and return it to one row on blur. View: notesViewHtml() one-line ellipsis that toggles .open on tap.
- VIN view field and edit label are full width. previousRecordsHtml() renders <details> without `open`.
- Test evidence: TESTS/test_rc19.py against RC19, plus earlier suites.

## RC18 additions

- Stored pictures: IndexedDB "rgbm-docs" / "pics" {id, blob, uploaded, uid}; attachment entry {attachmentId, kind:"Stored", name, mimeType, size, addedAt} on the record (syncs with raw_json). docUploadPending() uploads blobs not yet uploaded to storage "documents/<uid>/<id>.jpg" (x-upsert) right after saving and at every sync (after vehicle photos). docBlob(id) reads the phone copy, else downloads (authenticated) and caches it. docRemove deletes the phone copy and the cloud object.
- docCompress(canvas, gray): ≤1600 px; gray = luminance + 2–98 % contrast stretch, JPEG 0.6; colour JPEG 0.72.
- Google Drive code kept only for old links (kind "Google Drive"); Drive settings card no longer shown; Scan Document no longer needs Google.
- DOCUMENTATION/SUPABASE/7_Enable_Document_Storage.sql: private bucket "documents" (10 MB, image/jpeg) + select/insert/update/delete policies limited to the user's own folder.
- Test evidence: TESTS/test_rc18.py 16/16 (signed-in receipt picture black-and-white ≤1600 px uploaded to documents/<uid>/; small record entry; full-size viewer; insurance document saved offline and uploaded at next sync; second device downloads it; delete removes phone + cloud copy; old Drive links still open); against RC18: test_rc17 9/9, test_rc15 16/16, test_rc14r 31/31, touch_press14 9/9, rc7 19/19, rc6 24/24, rc5 25/25, rc4 36/36, rc3 12/12, rc2 28/28. test_rc16 / test_rc14d (Google Drive) retired.

## RC17 additions

- Global focusin handler (capture): for text-like inputs, textareas and selects, focusPlace() moves the field's label to visualViewport.offsetTop + max(56 px, 22% of visualViewport.height) by scrolling the nearest scrollable ancestor (.non-home-scroll, .receipt-modal, or the page). Runs at 60/320/650/1000 ms and on visualViewport resize for 1.5 s after focus (keyboard animation), then stops so it never fights the user's own scrolling. body.kb-open adds 60vh bottom padding to the scroller while a field is focused.
- Test evidence: TESTS/test_rc17.py 9/9 (simulated keyboard: Edit Vehicle Seller and VIN, Fuel Notes, Maintenance Notes, Insurance Email, receipt review Total; padding removed after; no fighting the user later); against RC17: test_rc16 15/15, test_rc15 16/16, test_rc14r 31/31, touch_press14 9/9, rc7 19/19, rc4 36/36. A real iPhone keyboard could not be simulated exactly.

## RC16 additions

- Vehicle vin field (already in the data model) is edited (#vehVin, spaces removed, upper case) and shown (viewField "VIN").
- Receipt crop onSave keeps a JPEG (0.85) of each cropped part in RECEIPT.blobs (memory only). Review sheet: #rcSaveDrive checkbox (localStorage RGBM_RC_SAVE_DRIVE remembers the choice; disabled until a folder is set). receiptUse → docSaveBlobs(blobs, vid) after filling the form: reconnects Google if needed (GIS preloaded when the sheet opens), then docSend() per part. docSend/docRefreshList/docRemove use docRecType() (Fuel / Maintenance / Insurance from the current screen). Fuel and Maintenance saves take DOC.pending; DOC.pending is reset when those forms open. Docs list on Fuel/Maintenance shows only when links exist.
- Test evidence: TESTS/test_rc16.py 15/15 (VIN; receipt picture to Drive for Fuel new entry, Maintenance existing record, unchecked = no upload, no folder = disabled); against RC16: test_rc15 16/16, test_rc14r 31/31, test_rc14d 39/40 (only the old guide-title check: section renamed "Documents and receipt pictures (Google Drive)"), touch_press14 9/9, rc7 19/19, rc6 24/24, rc5 25/25, rc4 36/36, rc3 12/12, rc2 28/28.

## RC15 additions

- vehicleTap → vehicleView, vehicleLong → openFuelFromHome (configured vehicles only).
- vehicleView: .vehicle-detail-actions rendered first in the card; CSS two columns, 9px padding / 14px text; photo frame min(50%, 210px). Landscape: actions grid-row 1, details row 2, photo spans.
- receiptPickHtml(key, value): selects for station (stations), fuelGrade (fuelGrades), provider (maintenanceProviders), category (maintenanceCategories), ethanolFree (Yes/No). Uses selectOther → the existing Other modal (Use Once / Save To List), z-index above the receipt sheet. Read value matched to the list case-insensitively; unmatched value kept as an extra option. receiptUse sets the form's Category from any chosen value.
- Test evidence: TESTS/test_rc15.py 16/16 (touch tap/hold on circles, vehicle page layout, review drop-downs with Use Once / Save To List); regressions against RC15: test_rc14r 31/31, test_rc14d 40/40, touch_press14 9/9, rc7 19/19, rc6 24/24, rc5 25/25, rc4 36/36, rc3 12/12, rc2 28/28.

## RC14 additions

- iOS Safari (confirmed on Ronnie's iPhone) ignores input.click() made at touchend after a hold, so RC10–RC13 holds did nothing. Hold now calls pbChooser(): a sheet whose buttons are <label>s wrapping real <input type=file> (opacity 0, full size), so the picker opens from the user's own tap with no script click. receiptStart/docStart with src "library" route there; camera tap path unchanged.
- Test evidence: TESTS/test_rc14r.py 31/31, TESTS/test_rc14d.py 40/40, TESTS/touch_press14.py 9/9 (touch: hold shows the sheet, no script-opened picker; tapping Choose From Photos opens the picker) against RC14.

## RC13 additions

- pressButton(label, act, extra): touchstart (preventDefault — stops iOS/Android long-press callout, selection and pointercancel), touchmove (>24 px cancels), touchend (preventDefault, decides tap vs hold ≥ 500 ms and opens the picker; touchend is a user-activation event), mousedown/mouseup for mouse, click for keyboard (ignored for 1.5 s after a handled press). RC10–RC12 used pointer events; on phones the system long-press fired pointercancel, so release did nothing.
- cropOpen(file, {title, hint, save, onSave(canvas)}) shared by Scan Document (onSave → JPEG → docSend) and Read Receipt (onSave → receiptReadCanvas, the former receiptRead after image loading).
- Test evidence: TESTS/test_rc13r.py 31/31 (receipts with crop), TESTS/test_rc13d.py 39/39 (documents), TESTS/touch_press.py 8/8 (real touch events: tap → camera, 0.8 s hold → photos, for Read Receipt and Scan Document; crop screen before reading), plus test_rc12.py, test_rc7.py, test_rc6.py against RC13.

## RC12 additions

- docCrop(file, vid): picture drawn to a canvas (max 2400 px), frame starts from RGBMReceipt.paperBox (auto paper detection), pointer events with touch-action:none for drag on touch screens; 28 px grab tolerance; minimum frame 5% of the picture. Rotate turns the picture 90° and keeps the frame. cropSave() → JPEG 0.85 of the frame only → docSend() (the former upload path).
- Test evidence: TESTS/test_rc12.py 39/39, TESTS/touch_crop.py (touch drag moves the corner) (crop by dragging, rotate, whole picture, cancel uploads nothing; uploaded JPEG size matches the frame) plus test_rc11.py, all against RC12.

## RC11 additions

- Google Cloud project "RGB Mileage" (rgb-mileage, number 174154543708) owned by the administrator's personal Gmail: Drive API + Picker API enabled; OAuth consent External / Testing (only listed test users can connect — add each user's Gmail under Google Auth Platform → Audience → Test users); Web client "RGB Mileage web" with JS origin https://hzzmbgth7t-beep.github.io; API key "RGB Mileage Picker" limited to the Picker API and https://hzzmbgth7t-beep.github.io/*.
- Google Identity Services token client (accounts.google.com/gsi/client) + Google Picker (apis.google.com/js/api.js), scope drive.file. DRIVE_CONFIG {clientId, apiKey, appId} in app.js; until filled, the feature shows "not set up".
- Access token kept per RGBM user (localStorage RGBM_DRIVE_TOKEN_<uid>, ~1 hour); when expired, the next tap reconnects (Google window), then asks again how to add the document.
- state.driveDocs {mode: subfolders|perVehicle, parent, vehicles{vid:folder}, sub{vid:folder}, account} syncs with the user's settings row.
- Test evidence: TESTS/test_rc11.py 34/34 (simulated Google: connect, picker, subfolder creation and reuse, per-vehicle folders, tap/hold, link-only storage, remove link, expired/revoked sign-in, per-user settings), test_rc10.py 30/30, test_rc7.py 19/19, test_rc6.py 24/24.
- Upload: Drive v3 multipart, JPEG (max 2400 px, quality 0.85). Link stored on the insurance record as attachments[] {attachmentId, kind:"Google Drive", name, url, driveFileId, mimeType, addedAt}. Existing record: saved at once. New record: held until Save (leaving prompts as unsaved changes).

## RC10 additions

- receiptButton(kind, append, label) renders one button with pointer handlers. The picker opens on pointerup (a user-activation event on touch), so iOS and Android allow it; hold ≥ 500 ms → library (no capture attribute), shorter → camera (capture="environment"). Click fallback (keyboard/mouse) → camera. Long-press callout and text selection are disabled on the button.
- Review sheet fields sit in a two-column grid (.rc-grid).
- Test evidence: TESTS/test_rc10.py 30/30, TESTS/touch_check.py (real touch events: tap → camera, 0.8 s hold → photos), test_rc7.py 19/19, test_rc6.py 24/24, all against RC10.

## RC9 additions

- receiptStart(kind, append, src): src "camera" sets capture="environment" on the hidden file input; "library" removes it, so the phone shows its photo picker. Reading is unchanged.
- Test evidence: TESTS/test_rc9.py 27/27 (both buttons, capture attribute, library read fills the form) plus test_rc7.py 19/19 and test_rc6.py 24/24, all against RC9.

## RC8 additions

- Reader core lives between /*RGBM_RECEIPT_START*/ and /*RGBM_RECEIPT_END*/ in app.js; source and bench in TESTS/receipt_bench (receipt_core.js, gen.py, bench.mjs). The bench runs the same core in Node with tesseract.js 5.1.1 and @napi-rs/canvas.
- Tesseract page mode 6 (one block) with row grouping; default mode 3/4 dropped right-aligned amounts. Background outside the paper is blanked rather than inverted.
- Reader assets are fetched only when Scan Receipt is used: tesseract.js@5.1.1 dist, tesseract.js-core@5.1.1, @tesseract.js-data/eng@1.0.0 4.0.0_best_int. Offline first use shows a clear message.
- Test evidence: TESTS/test_rc8.py 25/25 (real reader in Chromium on bench receipts, fill-in, corrections, Fill In Again, maintenance, offline failure, no picture stored); test_rc7.py 19/19; test_rc6.py 24/24; test_rc5.py 25/25; test_rc4.py 36/36; test_rc3.py 12/12; test_rc2.py 28/28; test_sync.py 33/33 — all against RC8. Bench: tune 309/324 (95%), held-back 235/252 (93%).

## RC7 additions

- LIST_DEFS maps each list to its record collection and fields. listMaterialize copies the current displayed order into state[key] and sets state.customizedLists[key]; activeList returns that order exactly (plus Other) for customized lists.
- Rename updates records whose field equals the old value exactly (Provider updates serviceProvider and provider) and stamps modifiedAt, so they sync.
- Linked sync compares settings too when the cloud has a settings row.
- Test evidence: TESTS/test_rc7.py 19/19; test_rc6.py 24/24; test_rc5.py 25/25; test_rc4.py 36/36; test_rc3.py 12/12; test_rc2.py 28/28; test_sync.py 33/33 — all against RC7.

## RC6 additions

- maintPickSelect(id, listName, value) renders a select with a blank first option, the saved list, the record's current value if missing from the list, and Other; onchange uses the existing selectOther/openOtherModal flow. saveOtherValueToState already handled any list name.
- maintPickList seeds state[listName] once from distinct record values when the list does not exist yet.
- Test evidence: TESTS/test_rc6.py 24/24; test_rc5.py 25/25; test_rc4.py 36/36; test_rc3.py 12/12; test_rc2.py 28/28; test_sync.py 33/33 — all against RC6.

## RC5 additions

- Users screen (route "users") calls POST /functions/v1/admin-users with actions list, create, set_password. The function verifies the caller's token with auth.getUser, requires a row in public.app_admins, and uses the project secret key (SUPABASE_SECRET_KEYS.default, falling back to SUPABASE_SERVICE_ROLE_KEY) for auth.admin calls.
- The app shows Manage Users only when GET /rest/v1/app_admins returns the caller's row (cached per user as RGBM_IS_ADMIN_<user id>, re-checked after each sync). Missing table or function → no admin UI and no errors.
- Temporary passwords: 12 random characters from crypto.getRandomValues (no look-alike characters), shown once with Share/Copy.
- Test evidence: TESTS/test_rc5.py 25/25 (admin detection, list, add, duplicate, invalid email, reset, share/copy, new user sign-in, non-admin blocked in app and in function, missing table); test_rc4.py 36/36; test_rc3.py 12/12; test_rc2.py 28/28; test_sync.py 33/33 — all against RC5.

## RC4 additions

- RGBM_GUIDE (between /*RGBM_GUIDE_START*/ and /*RGBM_GUIDE_END*/ in app.js) is generated by build_guide.py from USER-GUIDE.source.md; route "guide" renders it as collapsible sections with a contents list.
- cloudMarkLinked() records RGBM_CLOUD_OWNER alongside RGBM_CLOUD_LINKED. Sign-out keeps the owner. An unlinked sign-in by a different account with local data shows the switch card; cloudSwitchAccount() resets the device to blank, adopts the new account's cloud rows, and clears photo/sync bookkeeping and the Face ID lock. Upgraded devices copy LINKED into OWNER on launch.
- Welcome popup: CLOUD.welcomePending is set by password, Face ID, and email-link sign-in; shown after sync when no choice/switch/pause card is open; flag RGBM_WELCOME_<user id>. Already-signed-in devices are marked done on upgrade.
- Change Password uses PUT /auth/v1/user (CLOUD.passwordMode="change").
- Test evidence: TESTS/test_rc4.py 36/36 (guide, welcome, change password, second user, shared-device switch both ways, upgrade path); test_rc3.py 12/12; test_rc2.py 28/28; test_sync.py 33/33 — all run against RC4. TESTS/mock_supabase.py now models two users with row level security.

## RC3 additions

- initCloudSync opens the Cloud Sync screen on launch when there is no session and RGBM_CLOUD_SKIP_SIGNIN is not set; signing in (password or Face ID) clears the flag.
- cloudSync now calls render() when the choice card is set while already on the Cloud Sync screen; cloudPush does the same for the Sync Paused card.
- Test evidence: TESTS/test_rc3.py 12/12; TESTS/test_rc2.py 28/28; TESTS/test_sync.py 33/33 (two expectations updated for the new launch screen).

## F30-RC2 additions

- Ronnie's Circle K 11/30/2026 receipt (sunny photo, thermal print): "B89 [70/30]" was read as "BEY [70/30]" / "89 [78/38]", so no grade.
- gradeFromLine(): a code line may lose its letter ("89 [70/30]") or show the blend in ( ); a stand-alone code must still have the letter.
- receiptGradeSecondLook(): only when no grade was found on a fuel receipt — the line with a blend "[nn/nn]" (or the line above "PUMP No.") is cut from the 1000-px cleaned picture, enlarged and softened (two box-blur passes, threshold 200) and read again as a single line (PSM 7), up to 4 tries per line. Grade is filled only if a code is read; marked Check. Adds about 0.1–0.2 s.
- Test evidence: TESTS/test_f30rc2.js (11/30 receipt: full photo, tight crop, wide crop, top half, low-res — 89 in all 5).

## F30-RC3 additions

- Ronn: "The Read receipt button should offer to take a picture or open the camera roll and select in every place where an image can be added".
- pressButton() (Read Receipt, Add Another Part, Try Again, Scan Document) is now a plain button: one tap opens the sheet with **Take Photo** (camera) and **Choose From Photos**. Press-and-hold is gone. The sheet keeps real file inputs inside labels so iPhone opens the camera / photo picker from the tap.
- Cancel on "Add Another Part" goes back to the Receipt Read sheet.
- Vehicle Image (Add/Edit Vehicle): the plain file box is replaced by an **Add Image / Replace Image** button that opens the same sheet; the picture is kept until Save (VEH_PHOTO).
- Test evidence: TESTS/test_f30rc3.py.

## F30-RC4 additions

- Ronn: choosing Other for Location or Provider and adding an Other value made the screen flicker constantly.
- Cause: focusPlace() (RC26 keyboard placement) tried to move the Other pop-up's text box by scrolling the whole page; the pop-up is fixed, so it never moved, iOS scrolled back, the scroll event ran focusPlace() again — an endless loop.
- Fix: focusPlace() never scrolls the whole page, and leaves fields in small pop-ups (outside #app and the receipt sheet) to the phone. When the keyboard closes the page is put back at the top. While typing, the Other pop-up sits at the top of the screen, above the keyboard.
- Test evidence: TESTS/test_f30rc4.py (loop reproduced on rc3: 24 page moves in 2 s; rc4: 0; form fields still scroll into place) + test_f30rc3.py 17/17.
