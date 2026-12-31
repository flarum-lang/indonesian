# Paket bahasa Indonesia untuk [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/indonesian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/indonesian)
[![License](https://img.shields.io/packagist/l/flarum-lang/indonesian)](https://packagist.org/packages/flarum-lang/indonesian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/indonesian)](https://packagist.org/packages/flarum-lang/indonesian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/indonesian)](https://packagist.org/packages/flarum-lang/indonesian/stats)

Terjemahan bahasa Indonesia untuk Flarum dan ekstensi populer ([daftar lengkap](#status-terjemahan)). Memerlukan Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> atau yang lebih baru.

[Read in English](https://github.com/flarum-lang/indonesian/blob/2.x/README.md)

<!-- flarum-lines-start -->

Anda sedang melihat paket bahasa untuk **Flarum 2.x**. Anda dapat memeriksa versi yang digunakan forum Anda di beranda panel admin.

Apakah forum Anda menggunakan Flarum 1.x? [Buka paket bahasa untuk Flarum 1.x](https://github.com/flarum-lang/indonesian/tree/master).

<!-- flarum-lines-stop -->


## Menerjemahkan

**[Terjemahkan ke bahasa Indonesia di Weblate](https://weblate.rob006.net/languages/id/flarum2/)**

Terjemahan dikerjakan di Weblate, tanpa perlu kemampuan pemrograman atau Git. Anda juga dapat membuka pull request di [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (cabang `flarum2`, direktori `translations/id/`). Jangan mengedit berkas terjemahan di repositori ini: berkas tersebut dibuat secara otomatis dan perubahan Anda akan ditimpa.


## Pengelola

<!-- maintainers-start -->

Paket bahasa ini dikelola oleh [@realodix](https://github.com/realodix). Versi baru diterbitkan setelah disetujui oleh pengelola, atau secara otomatis setelah sekitar satu minggu jika tidak ada yang menanggapi.

<!-- maintainers-stop -->


## Instalasi

Dengan [Composer](https://getcomposer.org/), di direktori forum Anda:

<!-- install-command-start -->

```console
composer require "flarum-lang/indonesian:*"
```

<!-- install-command-stop -->

Dengan [Extension Manager](https://github.com/flarum/extension-manager): cari `flarum-lang/indonesian` di panel admin lalu instal.

Kemudian aktifkan paket bahasa di panel admin. Anda dapat menjadikannya bahasa default di halaman *Pengaturan Dasar* (*Basics*).


## Pembaruan

```console
composer update flarum-lang/indonesian
php flarum cache:clear
```

Extension Manager menghapus cache secara otomatis.


## Versi tidak stabil

Versi tidak stabil berisi terjemahan terbaru sebelum ditinjau dan dirilis. Instal dengan Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/indonesian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Untuk kembali ke versi stabil, jalankan perintah di bagian [Instalasi](#instalasi) dan hapus cache.


## Masalah dan saran

Laporkan di [GitHub](https://github.com/flarum-lang/indonesian/issues) atau di [forum](https://discuss.flarum.org/d/1358).


## Status terjemahan

### Inti Flarum

| Komponen | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/id/) |
| Validation | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/id/) |

### Ekstensi resmi

<!-- flarum-extensions-list-start -->

| Ekstensi | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/id/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/id/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/id/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/id/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/id/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/id/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/id/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/id/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/id/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/id/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/id/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/id/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/id/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/id/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/id/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/id/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/id/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/id/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/id/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/id/) |

<!-- flarum-extensions-list-stop -->

### Ekstensi Friends of Flarum

<!-- fof-extensions-list-start -->

| Ekstensi | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/id/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/id/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/id/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/id/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/id/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/id/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/id/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/id/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/id/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-checklist/id/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/id/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/id/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/id/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/id/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/id/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/id/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/id/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/id/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/id/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/id/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/id/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/id/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/id/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/id/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/id/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/id/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-widgets-core/id/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/id/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/id/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/id/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/id/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/id/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/id/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/id/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/id/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/id/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/id/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/id/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/id/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/id/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/id/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/id/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/id/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/id/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-news-widget/id/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/id/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/id/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/id/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/id/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-photoswipe/id/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/id/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/id/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/id/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/id/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/id/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/id/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/id/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/id/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/id/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/id/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/id/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/id/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/id/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/id/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/id/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/id/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-top-posters-widget/id/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/id/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/id/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/id/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/id/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/id/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/id/) |

<!-- fof-extensions-list-stop -->

### Ekstensi komunitas

<!-- various-extensions-list-start -->

| Ekstensi | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/id/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/id/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/id/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/id/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/id/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/id/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/id/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/id/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/id/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/id/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/id/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/id/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/id/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/id/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/id/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/id/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/id/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/id/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/id/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/id/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/id/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/id/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/id/) |
| [`datlechin/flarum-simple-tour-guide`](https://github.com/datlechin/flarum-simple-tour-guide) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-simple-tour-guide/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-simple-tour-guide/id/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/id/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/id/) |
| [`ekumanov/flarum-ext-inline-audio`](https://github.com/ekumanov/flarum-ext-inline-audio) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ekumanov-inline-audio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-inline-audio/id/) |
| [`ekumanov/flarum-ext-new-posts-notice`](https://github.com/ekumanov/flarum-ext-new-posts-notice) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ekumanov-new-posts-notice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ekumanov-new-posts-notice/id/) |
| [`ffans/geetest`](https://github.com/FFans/geetest) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ffans-geetest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ffans-geetest/id/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/id/) |
| [`forumaker/magicbb`](https://github.com/forumaker/magicbb) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/forumaker-magicbb/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicbb/id/) |
| [`forumaker/magicread`](https://github.com/forumaker/magicread) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/forumaker-magicread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/forumaker-magicread/id/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/id/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/id/) |
| [`huoxin/auto-follow-discussion`](https://github.com/huoxin233/flarum-ext-auto-follow-discussion) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huoxin-auto-follow-discussion/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-auto-follow-discussion/id/) |
| [`huoxin/relative-url`](https://github.com/huoxin233/flarum-ext-relative-url) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huoxin-relative-url/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huoxin-relative-url/id/) |
| [`huseyinfiliz/bump`](https://github.com/huseyinfiliz/bump) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-bump/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-bump/id/) |
| [`huseyinfiliz/custom-profile-page`](https://github.com/huseyinfiliz/custom-profile-page) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-custom-profile-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-custom-profile-page/id/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/id/) |
| [`huseyinfiliz/guest`](https://github.com/huseyinfiliz/guest) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-guest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-guest/id/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/id/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/id/) |
| [`huseyinfiliz/pickem`](https://github.com/huseyinfiliz/pickem) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-pickem/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-pickem/id/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/id/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/id/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/id/) |
| [`huseyinfiliz/traderfeedback`](https://github.com/huseyinfiliz/traderfeedback) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/huseyinfiliz-traderfeedback/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-traderfeedback/id/) |
| [`ianm/boring-avatars`](https://github.com/imorland/flarum-ext-boring-avatars) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-boring-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-boring-avatars/id/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/id/) |
| [`ianm/gravatar`](https://github.com/imorland/gravatar) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-gravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-gravatar/id/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/id/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/id/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/id/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/id/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/id/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/id/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/id/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/id/) |
| [`import-ai/flarum-webhook-notification`](https://github.com/import-ai/flarum-webhook-notification) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/import-ai-webhook-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/import-ai-webhook-notification/id/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/id/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/id/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/id/) |
| [`michaelbelgium/flarum-ai-autoreply`](https://github.com/MichaelBelgium/flarum-ai-autoreply) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/michaelbelgium-ai-autoreply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-ai-autoreply/id/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/id/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/id/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/id/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/id/) |
| [`quasimo/flarum-ext-llms-txt`](https://github.com/Quasimo/flarum-ext-llms-txt) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/quasimo-llms-txt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/quasimo-llms-txt/id/) |
| [`ralkage/flarum-ext-account-lockout`](https://github.com/Ralkage/flarum-ext-account-lockout) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ralkage-account-lockout/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-account-lockout/id/) |
| [`ralkage/flarum-ext-ad-management`](https://github.com/Ralkage/flarum-ext-ad-management) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ralkage-ad-management/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-ad-management/id/) |
| [`ralkage/flarum-ext-cap-captcha`](https://github.com/Ralkage/flarum-ext-cap-captcha) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ralkage-cap-captcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-cap-captcha/id/) |
| [`ralkage/flarum-ext-word-censor`](https://github.com/Ralkage/flarum-ext-word-censor) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ralkage-word-censor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-censor/id/) |
| [`ralkage/flarum-ext-word-counter`](https://github.com/Ralkage/flarum-ext-word-counter) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ralkage-word-counter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-word-counter/id/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/id/) |
| [`resofire/blog-cards`](https://github.com/ResofireV2/blog-cards) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/resofire-blog-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-blog-cards/id/) |
| [`resofire/menu-control`](https://github.com/ResofireV2/menu-control) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/resofire-menu-control/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/resofire-menu-control/id/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/id/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-dependency-collector/id/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-money/id/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/id/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/id/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/id/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/id/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/id/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/id/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/id/) |
| [`vlssu/flarum-cravatar`](https://github.com/vlssu/flarum-cravatar) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/vlssu-cravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/vlssu-cravatar/id/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-discussion-cards/id/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-recycle-bin/id/) |
| [`yippy/flarum-ext-auth-ldap`](https://github.com/Yippy/flarum-ext-auth-ldap) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/yippy-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-auth-ldap/id/) |
| [`yippy/flarum-tag-with-themes`](https://github.com/Yippy/flarum-tag-with-themes) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/yippy-tag-with-themes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/yippy-tag-with-themes/id/) |

<!-- various-extensions-list-stop -->

### Ekstensi premium

<!-- premium-extensions-list-start -->

| Ekstensi | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/id/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Status terjemahan](https://weblate.rob006.net/widgets/flarum2/id/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/id/) |

<!-- premium-extensions-list-stop -->


## Kredit

Paket bahasa ini adalah bagian dari [kolektif penerjemahan Flarum](https://github.com/rob006-software/flarum-translations).

Terjemahan tanggal berasal dari [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/id.js).
