# Azerbaijani language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/azerbaijani?color=success&label=stable)](https://packagist.org/packages/flarum-lang/azerbaijani)
[![License](https://img.shields.io/packagist/l/flarum-lang/azerbaijani)](https://packagist.org/packages/flarum-lang/azerbaijani)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/azerbaijani)](https://packagist.org/packages/flarum-lang/azerbaijani/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/azerbaijani)](https://packagist.org/packages/flarum-lang/azerbaijani/stats)

Azerbaijani translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> or newer.

[Azərbaycan dilində oxuyun](https://github.com/flarum-lang/azerbaijani/blob/2.x/README-az.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 2.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 1.x? [Go to the language pack for Flarum 1.x](https://github.com/flarum-lang/azerbaijani/tree/master).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Azerbaijani on Weblate](https://weblate.rob006.net/languages/az/flarum2/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (`flarum2` branch, `translations/az/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

**This language pack has no maintainer.** Nobody reviews its translations, and new versions are published automatically after about a week.

If you speak this language and want to look after this language pack, write in [this discussion](https://discuss.flarum.org/d/27519-the-flarum-language-project).

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/azerbaijani:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/azerbaijani` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/azerbaijani
php flarum cache:clear
```

Extension Manager clears the cache by itself.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/azerbaijani:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/azerbaijani/issues) or on the [forum](https://discuss.flarum.org/d/40171).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/az/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/az/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/az/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/az/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/az/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/az/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/az/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/az/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/az/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/az/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/az/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/az/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/az/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/az/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/az/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/az/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/az/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/az/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/az/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/az/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/az/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/az/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/az/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/az/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/az/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/az/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/az/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/az/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/az/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/az/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/az/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/az/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/az/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/az/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/az/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/az/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/az/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/az/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/az/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/az/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/az/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/az/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/az/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/az/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/az.js).
