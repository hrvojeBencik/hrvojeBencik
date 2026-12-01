## Hi, I'm Hrvoje 👋

I build mobile apps and ship them to the App Store and Google Play, mostly in **Flutter**. I handle the whole
product: architecture, backend, testing, store release, and what happens after launch. I also write native
**macOS** tools in Swift and make small mobile games in **Godot**.

🌐 [hrvojebencik.dev](https://hrvojebencik.dev)

### Featured: [Oboje](https://github.com/hrvojeBencik/oboje)

Shared lists, money and calendar for couples ([oboje.app](https://oboje.app/)). A local-first Flutter app: the UI
works against SQLite (Drift) and a sync engine with an outbox, Realtime channels and a periodic pull keeps both
phones in step with Supabase. Postgres with row-level security on every table, five tested Deno edge functions,
batched partner push notifications through FCM, an iOS widget, 8 languages, and about 75k lines of Dart with
209 test files.

### Open source

| Project | What it is | Stack |
|---|---|---|
| [**Hotplate**](https://github.com/hrvojeBencik/hotplate) | Flutter run and hot reload on save from any editor. Native macOS app, menu bar panel and CLI | Swift, SwiftUI |
| [**Headroom**](https://github.com/hrvojeBencik/headroom) | Review-first disk cleanup for developer Macs, plus safe relocation of projects and caches to an external SSD | Swift, SwiftUI |
| [**дактило.тип**](https://github.com/hrvojeBencik/fast-typing) | Typing trainer and exam simulator for the Serbian typist class exam, Cyrillic and Latin ([live](https://hrvojebencik.github.io/fast-typing/)) | Vanilla JS |

Hotplate and Headroom are signed, notarized and installable with Homebrew: `brew install hrvojebencik/tap/hotplate`.

### Games on the stores (source on GitHub)

| Game | Stores | Stack |
|---|---|---|
| [**Prism Loop**](https://github.com/hrvojeBencik/prism-loop): one-tap colour sort puzzle, 60 levels, 16 store languages | [App Store](https://apps.apple.com/app/id6825379464) · [Google Play](https://play.google.com/store/apps/details?id=dev.hrvojebencik.prismloop) | Godot 4, GDScript, gdUnit4 |
| [**Mine Crawler**](https://github.com/hrvojeBencik/mine_crawler): infinite minesweeper roguelike with chunked procedural generation | [App Store](https://apps.apple.com/app/id6760539827) · [Google Play](https://play.google.com/store/apps/details?id=dev.hrvojebencik.mine_crawler) | Flutter, BLoC, Firebase |
| [**2048: Merge Quest**](https://github.com/hrvojeBencik/infinite-2048): 2048 as a 50-level campaign with special tiles | [Google Play](https://play.google.com/store/apps/details?id=dev.hrvojebencik.mq) | Flutter, BLoC, Firebase |

### Shipped products (private code)

- [**Lootique**](https://www.lootique.io/): AI-assisted collectible scanner with collection tracking and market research. Founder build. [App Store](https://apps.apple.com/us/app/lootique-collectible-scanner/id6741154612) · [Google Play](https://play.google.com/store/apps/details?id=io.lootique.app)
- [**Trippergram**](https://www.trippergram.com/): marketplace connecting local guides and travellers, with requests, chat and tour booking. Engineering lead.
- [**Yeniro**](https://www.yeniro.com/): marketplace for discounted surplus food from nearby venues, with online payment. Engineering lead.

Happy to walk through any of the private code in an interview.

### Toolbox

- **Mobile:** Flutter, Dart, BLoC, Clean Architecture, get_it + injectable, freezed, Hive, Drift (SQLite)
- **Native:** Swift, SwiftUI, AppKit
- **Games:** Godot 4, GDScript, gdUnit4
- **Backend:** Firebase, Supabase, Postgres, Node.js / TypeScript
- **Web:** Next.js, React, Tailwind CSS, Sanity
- **Shipping:** App Store Connect, Google Play Console, RevenueCat, AdMob, GitHub Actions, scripted store publishing
