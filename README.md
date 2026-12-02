# VocabLock

Private iPhone vocabulary app: Flutter/Dart for the app, SwiftUI/WidgetKit for the Lock Screen widget. The approved lavender/glass UI now includes offline content management, backup and a private **PostgreSQL** backend. Backend verification is local; no public service or distribution has been created.

**Hướng dẫn setup bằng tiếng Việt:** [SETUP.md](SETUP.md) — chạy offline,
PostgreSQL/API, nối Simulator, cập nhật bộ Voices và xử lý lỗi thường gặp.

## Implemented

- Four sections: home, daily tasks, statistics and device-local profile.
- Learning hub, resumable flashcards, Vietnamese meaning typing practice, review filters, searchable vocabulary and safe word details.
- Flashcard/review cards flip on tap; swipe right for remembered or left for forgotten, with recall buttons, reduced-motion support and retry-safe progress saving.
- Persistent favorites, daily goals and light/dark/system appearance; native English pronunciation with honest unavailable-voice feedback.
- Real streaks, daily counts and 7/30-day activity, never invented values from the reference.
- Ten bundled Voices Units with 712 English/Vietnamese entries, available offline.
- Native rectangular Lock Screen widget with a deterministic two-hour timeline proposal and offline sample fallback.
- `vocablock:///word/focus` deep links and safe missing-word handling.
- Flutter method channel to publish selected-set/due words atomically to an authorized App Group; clear snapshots on account change.
- Snapshot validation, 24-hour expiry and fallback entries scheduled at expiry.
- SQLite account-scoped storage, atomic set snapshots, retained history and revision-conflict checks.
- Persisted flashcard/review/quiz sessions with immutable question/word snapshots and resumable cursor.
- Transactional answers, progress and pending events; duplicate submissions cannot advance the same cursor twice.
- Version-1 review scheduling and deterministic typing practice scored from saved meanings, without changing the review schedule.
- A bounded outbox coordinator with single-flight requests, receipt validation, retry-safe IDs and account checks.

The UI writes actual learning results to SQLite, now with editable sets/words, validated CSV/JSON import (500 words/set), persistent active-set selection and versioned backup/restore via iOS Files. Transactional restore keeps old data intact on malformed import and retains one prior recovery copy after success. Credentials are excluded; backup files are not encrypted and restore only to the same profile.

`backend/` contains a private Node.js API backed by PostgreSQL, with invite-only registration, scrypt password hashes, revocable expiring sessions, per-user JSONB snapshots and authenticated content-only sharing codes. See `backend/README.md` for local setup and API contracts. The app stores sessions in iOS Keychain and uses a separate SQLite file for each account. Signing in never silently uploads the guest profile.

Sync is manual with whole-account revision compare-and-swap, not automatic event merging. Conflicting edits preserve both copies; export backup before choosing explicit server download. A clean second device can download the newer snapshot. `ReviewGateway` is the older event-upload boundary; PostgreSQL sync uses `CloudSync` instead.

## Collection Folders

In **Bộ từ của bạn**, use **Tạo folder** beside **Tạo bộ từ** to organize
personal and common sets. Open a folder to create a set directly inside it.
Each set's menu offers **Chuyển bộ từ**; choose a folder or **Ngoài folder**
to return it to the main list. Folder menus support renaming and deletion.
Deleting a folder preserves its sets, words and study progress.

Folders have one level, with at most 100 folders and 100 sets per folder.
Organization is account-local and included in backups and manual account sync
as the validated optional `folders` preference. Older backups without folders
remain supported. Update the backend alongside the app before syncing folders;
an older backend rejects the new preference. No database migration is required.

Learning publishes selected-set/due-word widget snapshots when App Groups is configured. Without an authorized shared container, the app reports unavailable and the widget uses labeled offline samples. Its system accessory size cannot reproduce the reference's oversized card. Hardware signing/App Groups checks remain open.

The widget experimentally requests 20-second intervals, precomputing 96 entries
(about 32 minutes) per timeline and requesting the next batch at its end.
Apple recommends timeline entries at least about five minutes apart; iOS may
skip or defer this experimental schedule. It is not a screen-wake trigger or
a guaranteed 20-second rotation. Shared vocabulary expires after 24 hours and
falls back to labeled samples until the app publishes fresh content.

## Fixed Study Lessons

Open **Trang chủ > Đang học > Chọn bài**. Each collection is split into
consecutive lessons of up to 10 words: a 99-word collection has nine 10-word
lessons and one 9-word lesson. Words follow stable ID order, not random sampling.
Both **Lật thẻ** and **Gõ nghĩa** use the selected lesson's exact words/order.
Home shortcuts start that lesson; each mode resumes its own saved position.

Choose any earlier lesson to revisit it. Completing a lesson offers **Học lại
bài này**, switching practice mode for the same lesson, **Sang bài tiếp theo**,
and **Về danh sách bài**. Replay starts a new attempt without deleting history.
Selection is saved per collection and included in local/cloud backups.
Lesson counts show the furthest saved position per mode, not correct-answer
counts; replay does not reduce these counts. **Ôn tập** remains a separate
due-date queue. Flashcard replay still affects the existing review scheduler;
typing does not change due dates.

Adding/removing words can shift lesson boundaries. Only sessions with the same
ordered word IDs match a current lesson; stale terms/meanings cannot resume.
Typing progress also requires unchanged terms/meanings. Old sessions are kept
as history even when they no longer match a lesson.

## Typing Practice / Go Nghia

Open **Gõ nghĩa**, read the English word and type its Vietnamese meaning.
**Kiểm tra** saves one correct/incorrect result and shows feedback without
changing the displayed word. **Tiếp theo** advances the screen without saving
again. Practice works offline and needs only one word, not four distinct meanings.

CSV import already supports just two columns; IPA and examples are optional:

```csv
term,meaning
Improve,Cải thiện
Curious,"Tò mò, ham tìm hiểu"
```

Any saved meaning separated by a comma or semicolon is accepted, as is the full
saved meaning. Capitalization and extra whitespace are ignored; Vietnamese
accents are required. No substring, fuzzy matching or unlisted synonym guessing
is used. V1 does not normalize equivalent NFC/NFD Unicode encodings. Quote CSV
fields that contain commas; the existing 1 MB / 500-word import limits remain.
`term` must be the English prompt and `meaning` its Vietnamese answer for this
exercise; importing an English definition does not automatically translate it.

Completed checks count toward daily activity, streaks and practice tasks, but
do not change review stages/due dates. Unsubmitted drafts are not saved. Reopening
after a check resumes at the next unanswered word, not the previous feedback.
Old quiz sessions/history/backups remain readable. Unfinished practice whose
remaining terms/answers changed starts afresh using current content, without
deleting old results or changing review progress. `quiz` is only the internal
storage/event identifier. New questions use an empty `choices` list. Update the
backend before updated clients upload these snapshots; older clients do not
support resuming the new typing sessions (no downgrade compatibility promise).

## Requirements and running

### Voices Upper Intermediate vocabulary

Installs include **10 Voices Upper Intermediate Units (712 entries)** from the
user-supplied PDF, without requiring a login or network. Importable per-Unit CSVs
and source metadata live in `data/csv/voices_upper_intermediate/`. Meanings are
Vietnamese; examples and IPA retain the original content. English definitions
remain in the manifest. `meanings_vi.json` is the reproducible translation source.
Revision 2 updates existing Voices profiles without resetting their study data.
The initial Voices migration intentionally replaces all
old local vocabulary and progress once per profile, preserving accounts and
settings; later imports and study progress are not reset. Open Home >
**Bộ từ**, choose a common set, then **Chọn bộ này để học**. Personal collections
remain editable; common sets are read-only and progress is stored separately
for each local profile/account.

To download new common content automatically after startup, build with
`--dart-define=VOCABLOCK_API_URL=https://YOUR_REACHABLE_API_HOST`. Without this
flag the bundled offline catalog still works and the screen explains that no
server is configured. See `backend/README.md` for local Simulator setup,
PostgreSQL catalog publishing and the read-only anonymous API contract.
Configuring a URL does not deploy a server or publish the app to the App Store.

Flutter 3.29.2 / Dart 3.7.2 or compatible SDK; Xcode and an iOS simulator runtime. Deployment target: iOS 17, iPhone only. No toolchain upgrade is required by this change.

```sh
flutter pub get
flutter devices
flutter run -d <device-id>
```

For a real iPhone, open `ios/Runner.xcworkspace` in Xcode, select **Runner** scheme, and configure your own signing team for **both Runner and VocabLockWidget**. Use a unique app bundle ID and matching child ID for the extension. No team/credentials are committed. Simulator/unsigned builds do not prove Personal Team or App Groups support.

Launch the app once after installing. Customize the iPhone Lock Screen, choose its widget area below the clock, and add VocabLock's rectangular widget. Tap a word to open details. The app includes these instructions.

## App Groups integration — off by default

App Groups remain opt-in through the shared entitlement template and local configuration described in `SETUP.md`, section 9. Default widget mode uses bundled samples, not personal data.

Only if your provisioning configuration authorizes App Groups:

1. Add the same authorized App Group in Signing & Capabilities for **Runner** and **VocabLockWidget**.
2. Set build setting `VOCABLOCK_APP_GROUP` to that exact group ID for **both targets and all configurations**. Keep the entitlement and build setting identical.
3. Build/reinstall. Choose a set in **Bộ sưu tập > Chọn bộ này để học**. The widget automatically uses the same study set; no separate widget selection is needed. Open **Cá nhân > Widget màn hình khóa > Cập nhật bộ widget** to retry publishing.
4. Verify the widget displays **Bộ đang học**, not **Từ mẫu**. iOS decides when to process the reload request.

Both targets read `VocabLockAppGroup` from Info.plist. The app writes `vocabulary-snapshot.json` atomically with no token/progress. Expired, malformed, future-dated, unsupported or oversized snapshots are rejected. Do not enable unauthorized entitlements merely to make a build succeed.

On November 13, the owner confirmed the widget appears on a physical iPhone. Selected-set delivery via authorized App Groups remains unverified. See `docs/verification/device-readiness.md` for remaining hardware steps. The legacy optional `widget_set` preference remains accepted in backups/cloud snapshots for compatibility, but no longer controls the widget; `active_set` is the sole selection.

## Verify

```sh
flutter analyze
flutter test
flutter test integration_test/local_store_test.dart -d <ios-simulator-id>
flutter drive --driver test_driver/reference_ui.dart \
  --target integration_test/reference_ui_test.dart -d <ios-simulator-id>
flutter drive --driver test_driver/reference_ui.dart \
  --target integration_test/content_flow_test.dart -d <ios-simulator-id>
swift test --package-path native/VocabLockCore
flutter build ios --simulator --debug -t lib/main.dart
flutter build ios --release --no-codesign -t lib/main.dart
```

Native packaging checks can also run on an available simulator:

After an integration test, first run the simulator build targeting `lib/main.dart` shown above: Flutter's generated Xcode configuration may otherwise retain the temporary test entrypoint, which no longer exists.

```sh
xcodebuild test -workspace ios/Runner.xcworkspace -scheme Runner \
  -destination 'platform=iOS Simulator,id=<simulator-id>' \
  -only-testing:RunnerTests -parallel-testing-enabled NO CODE_SIGNING_ALLOWED=NO
```

The `--no-codesign` build produces **unsigned** device output, not an installable signed IPA. The simulator app includes `Runner.app/PlugIns/VocabLockWidget.appex`.

To check deep links, substitute an available simulator ID:

```sh
xcrun simctl openurl <simulator-id> vocablock:///word/focus
```

If the simulator asks to open VocabLock, confirm and inspect **Focus** details, not just the command's exit code.

## Layout and next gate

- `lib/main.dart`: persistent local-profile bootstrap, themes and deep-link navigation.
- `lib/ui/`: reference-led screens and shared visual primitives.
- `lib/features/learning_controller.dart`: SQLite-backed UI orchestration and settings.
- `lib/domain/`: pure review scheduler, event contract, typing question generator and meaning matcher.
- `lib/data/local_store.dart`: SQLite schema, snapshots, progress, outbox and sessions.
- `lib/sync/sync_service.dart`: gateway contract and bounded upload coordinator, without a transport implementation.
- `assets/voices_catalog.json`: full offline catalog and PostgreSQL seed.
- `data/csv/voices_upper_intermediate/`: 10 importable CSVs and source metadata.
- `assets/vocabulary_sample.json`: first six Voices entries, native widget fallback in both native bundles.
- `ios/VocabLockWidget/`: provider/view, shared-file adapter and extension config.
- `native/VocabLockCore/`: pure Swift models/timeline, tested on macOS, compiled into both iOS targets.
- `test/`: domain, real SQLite FFI, outbox, routing, existing UI and bridge tests.
- `integration_test/`: native SQLite plugin persistence check on iOS.
- `docs/verification/widget-spike.md`: evidence and remaining real-device checks.
- `docs/superpowers/plans/2026-11-10-flutter-m0-execution.md`: current stack amendment and execution record.
- `docs/superpowers/plans/2026-11-10-offline-core-execution.md`: subsequent non-UI execution ledger.
- `docs/verification/offline-core.md`: integration contract, verification and remaining work.
- `docs/verification/reference-ui.md`: UI scope, rendering evidence and limitations.
- `docs/design/reference-approved.png`: user-supplied visual reference.

Next gate: configure a private HTTPS API/database for actual devices, complete signing/App Groups on the owner's iPhone, and verify Files/audio/Lock Screen behavior on hardware. See `docs/verification/postgresql-phases.md` for current scope. Local tests do not establish physical widget delivery, public deployment or unattended cloud sync.
# Learning-English
