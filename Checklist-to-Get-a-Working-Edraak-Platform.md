# Overview

This is a checklist for building a fresh Edraak installation. It applies both on devstack and production. If the list is missing something. Please consider updating it!

## Optional Features
All `edraak_*` modules are disabled by default and guarded with features with the following convention:

 - `FEATURES['EDRAAK_UNIVERSITY_APP'] = True`
 - `FEATURES['EDRAAK_I18N_APP'] = True`

Some modules have additional features like:

 - `FEATURES['EDRAAK_UNIVERSITY_CSV_EXPORT']`

Except for `ENABLE_ARABIC_MATHJAX=True` and `FALLBACK_TO_ENGLISH_TRANSCRIPTS=False` the commands below should help to provide you an overview of those features:

 - `$ git grep EDRAAK_`
 - `$ git grep EDRAAK_ | grep -oE '[0-9A-Z_]{3,}' | sort | uniq`

## Making KAFD/ForUs Works
The `edraak_forus` app expects the country field to be enabled in the registration form, otherwise it just won't work. This can be enabled with Ansible configuration, but also can be enabled in the `lms.env.json` file:

```js
    "REGISTRATION_EXTRA_FIELDS": {
        // ... other settings ...
        "country": "required",
        // ... other settings ...
    }, 
```

## Mandatory Features

While it is desired to have all Edraak features guarded with feature flags. Some features are simply hardcoded within the platform for various reasons. Few examples are highlighted below:

 - Although the `DefaultLocaleMiddleware` is enabled and disabled using `EDRAAK_I18N_APP` it is always added to `MIDDLEWARE_CLASSES` because of implementation difficulties otherwise.
 - Same applies for the `UniversityIDTab` and `EDRAAK_UNIVERSITY_APP`. The tab is always added and hardcoded into the platform, but can be disabled through the course feature.
 - The XModule field `enable_university_id` for courses is always visible. However it won't have an effect unless the `EDRAAK_UNIVERSITY_APP` is enabled. edX platform does not support conditional course fields.
 - All inline changes outside the `edraak_*` apps. While it is OK to have some, we should always contribute it to edX to keep them at the minimum.

## Assets Compilation
University ID and other fixes require asset processing before they fully work.

## Requirement Installations
University ID, requires `paver install_prereqs` and restart the server in order for the tab to work properly. If the tab doesn't show on a specific course, (it is a known issue from edX) the solution is to click "Save" in the advanced configuration page to make it appear.

## Database Migrations
The database migrations for `edraak_*` app won't run unless the feature is enabled in the `{lms,cms}.env.json` file. However, disabling the feature won't rollback the migration. This has to be done manually, and of course, carefully.

## Making the Arabic a Default Language
The code now fully supports a default site language (unlike edX's). This is still needs to be enabled using the DarkLang configuration in the admin panel *and* by setting the `"LANGUAGE_CODE": "ar"` in the `*.env.json` files. 

On the devstack the following commands need to be run in order for the DarkLang configs to work:

```
$ mysql_tzinfo_to_sql /usr/share/zoneinfo | sudo mysql -D mysql -u root
$ sudo mysql -u root -e "flush tables;" mysql 
```

Add the following configs to the DarkLang `ar,en`, it should work now.

## Dual Language Site
To enable English/Arabic language switching enable `SHOW_LANGUAGE_SELECTOR` feature. This allows the `en/ar` buttons to appear.

One thing to note that you also need to have the correct DarkLang configs enabled.

### Fixing Legacy DarkLang Bug
```
DELETE FROM user_api_userpreference WHERE `key` = "dark-lang";
```

## Use the Edraak Theme
To activate comprehensive theme in lms.env.json:

* `ENABLE_COMPREHENSIVE_THEMING: true,`
* `COMPREHENSIVE_THEME_DIRS: ["/edx/app/edxapp/themes"],`
* `DEFAULT_SITE_THEME: "edraak-platform-theme",`
* `EDXAPP_COMPREHENSIVE_THEME_LOCALE_PATHS: theme/conf/locale` (possibly)

The theme is available at https://github.com/Edraak/edraak-platform-theme

## Enable the Edraak Marketing Site
Follow the [edX's guide](https://github.com/edx/edx-platform/wiki/Alternate-site-for-marketing-links). To get something to start with for `MKTG_URLS` here's a sample:

```
"MKTG_URLS": {
    "ROOT": "http://localhost:8000",
    "ABOUT": "/about-us/",
    "PRIVACY": "/privacy-policy/",
    "TOS": "/terms-of-service/",
    "COURSES": "/courses/",
    "CONTACT": "/help/center/",
    "HELP_CENTER": "/help/center/",
    "BLOG": "/blog/"
}
```

## Enabling PDF Certificates
 - Enable both of `EDRAAK_CERTIFICATES_APP` and `ORGANIZATIONS_APP` features.
 - Install `libmagickwand` in the system: `$ apt-get install libmagickwand-dev`

## Enabling HTML Certificate (Not Used)

Although documented by [edX](http://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/latest/configuration/enable_certificates.html). I spent a day to figure it out. Especially that edX maintains four different certificate generation methods (3 PDFs and one HTML)!

Anyway here's what I did to get it working:

1) `"CERTIFICATES_HTML_VIEW": true` in both `{lms,cms}.env.json` files

2) Advanced settings: Enable **Certificate Web/HTML View Enabled** for the course

3) Some configuration in [`/admin/certificates/`](http://localhost:8000/admin/certificates/)

4) More configuration in [`/admin/organizations/`](http://localhost:8000/admin/organizations/)

5) Even more configuration in [`/admin/course_modes/`](http://localhost:8000/admin/course_modes/)

6) _Suddenly_, you’ll have the **Certificate** button displayed in the **Settings** dropdown  in Studio

  * [`/certificates/course-v1:edX+DemoX+Demo_Course`](http://localhost:8001/certificates/course-v1:edX+DemoX+Demo_Course)

  * Click on **Preview Certificate** button

This is how it looks like:

<kbd>
<img width="250" src="img/html-cert.png" alt="HTML Certificates" />
</kbd>