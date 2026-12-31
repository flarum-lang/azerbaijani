# [Flarum](https://flarum.org/) üçün Azərbaycan dili paketi

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/azerbaijani?color=success&label=stable)](https://packagist.org/packages/flarum-lang/azerbaijani)
[![License](https://img.shields.io/packagist/l/flarum-lang/azerbaijani)](https://packagist.org/packages/flarum-lang/azerbaijani)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/azerbaijani)](https://packagist.org/packages/flarum-lang/azerbaijani/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/azerbaijani)](https://packagist.org/packages/flarum-lang/azerbaijani/stats)

Flarum və populyar genişləndirmələr üçün Azərbaycan dilinə tərcümələr ([tam siyahı](#tərcümə-vəziyyəti)). Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> və ya daha yeni versiya tələb olunur.

[Read in English](https://github.com/flarum-lang/azerbaijani/blob/2.x/README.md)

<!-- flarum-lines-start -->

Siz **Flarum 2.x** üçün dil paketinə baxırsınız. Forumunuzun hansı versiyadan istifadə etdiyini admin panelinin əsas səhifəsində yoxlaya bilərsiniz.

Forumunuz Flarum 1.x istifadə edir? [Flarum 1.x üçün dil paketinə keçin](https://github.com/flarum-lang/azerbaijani/tree/master).

<!-- flarum-lines-stop -->


## Tərcümə

**[Weblate-də Azərbaycan dilinə tərcümə edin](https://weblate.rob006.net/languages/az/flarum2/)**

Tərcümələr Weblate-də edilir, proqramlaşdırma və ya Git bilmək lazım deyil. Həmçinin [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) repozitoriyasında pull request aça bilərsiniz (`flarum2` budağı, `translations/az/` qovluğu). Bu repozitoriyadakı tərcümə fayllarını redaktə etməyin: onlar avtomatik yaradılır və dəyişiklikləriniz silinəcək.


## Məsul şəxslər

<!-- maintainers-start -->

**Bu dil paketinin məsul şəxsi yoxdur.** Tərcümələri heç kim yoxlamır və yeni versiyalar təxminən bir həftə sonra avtomatik dərc olunur.

Bu dili bilirsinizsə və bu dil paketi ilə məşğul olmaq istəyirsinizsə, [bu müzakirədə](https://discuss.flarum.org/d/27519-the-flarum-language-project) yazın.

<!-- maintainers-stop -->


## Quraşdırma

[Composer](https://getcomposer.org/) ilə, forumunuzun qovluğunda:

<!-- install-command-start -->

```console
composer require "flarum-lang/azerbaijani:*"
```

<!-- install-command-stop -->

[Extension Manager](https://github.com/flarum/extension-manager) ilə: admin panelində `flarum-lang/azerbaijani` paketini tapın və quraşdırın.

Sonra admin panelində dil paketini aktivləşdirin. *Əsaslar* (*Basics*) səhifəsində onu standart dil kimi seçə bilərsiniz.


## Yeniləmə

```console
composer update flarum-lang/azerbaijani
php flarum cache:clear
```

Extension Manager keşi özü təmizləyir.


## Qeyri-sabit versiya

Qeyri-sabit versiyada hələ yoxlanılmamış və buraxılmamış ən yeni tərcümələr var. Onu Composer ilə quraşdırın:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/azerbaijani:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Sabit versiyalara qayıtmaq üçün [Quraşdırma](#quraşdırma) bölməsindəki əmri icra edin və keşi təmizləyin.


## Problemlər və təkliflər

Onları [GitHub](https://github.com/flarum-lang/azerbaijani/issues)-da və ya [forumda](https://discuss.flarum.org/d/40171) bildirin.


## Tərcümə vəziyyəti

### Flarum nüvəsi

| Komponent | Vəziyyət |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/az/) |
| Validation | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/az/) |

### Rəsmi genişləndirmələr

<!-- flarum-extensions-list-start -->

| Genişləndirmə | Vəziyyət |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/az/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/az/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/az/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/az/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/az/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/az/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/az/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/az/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/az/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/az/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/az/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/az/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/az/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/az/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/az/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/az/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/az/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum genişləndirmələri

<!-- fof-extensions-list-start -->

| Genişləndirmə | Vəziyyət |
| --- | --- |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/az/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/az/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/az/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/az/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/az/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/az/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/az/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/az/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/az/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/az/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/az/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/az/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/az/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/az/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/az/) |

<!-- fof-extensions-list-stop -->

### Cəmiyyət genişləndirmələri

<!-- various-extensions-list-start -->

| Genişləndirmə | Vəziyyət |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/az/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/az/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/az/) |
| [`huseyinfiliz/notificationhub`](https://github.com/huseyinfiliz/notificationhub) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/huseyinfiliz-notificationhub/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-notificationhub/az/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/az/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/az/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/az/) |
| [`ramon/avocado`](https://github.com/ram0ng1/avocado) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/ramon-avocado/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-avocado/az/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Tərcümə vəziyyəti](https://weblate.rob006.net/widgets/flarum2/az/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/az/) |

<!-- various-extensions-list-stop -->

### Premium genişləndirmələr

<!-- premium-extensions-list-start -->

| Genişləndirmə | Vəziyyət |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Təşəkkürlər

Bu dil paketi [Flarum tərcümə kollektivinin](https://github.com/rob006-software/flarum-translations) bir hissəsidir.

Tarix tərcümələri [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/az.js) layihəsindən götürülüb.
