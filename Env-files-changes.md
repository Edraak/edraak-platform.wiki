## Changes for theme
To activate comprehensive theme in lms.env.json:

* `ENABLE_COMPREHENSIVE_THEMING: true,`
* `COMPREHENSIVE_THEME_DIRS: ["/edx/app/edxapp/themes"],`
* `DEFAULT_SITE_THEME: "edraak-platform-theme",`

The theme is available at https://github.com/Edraak/edraak-platform-theme

## CMS AWS.PY
```
diff --git a/cms/envs/aws.py b/cms/envs/aws.py
index 4664e47..ba322fb 100644
--- a/cms/envs/aws.py
+++ b/cms/envs/aws.py
@@ -406,6 +406,25 @@ DEPRECATED_ADVANCED_COMPONENT_TYPES = ENV_TOKENS.get(
 
 VIDEO_UPLOAD_PIPELINE = ENV_TOKENS.get('VIDEO_UPLOAD_PIPELINE', VIDEO_UPLOAD_PIPELINE)
 
+
+################ Edraak Apps ###############
+
+if FEATURES.get('EDRAAK_RATELIMIT_APP'):
+    # Keep in sync with {cms,lms}/envs/{test,aws}.py
+    INSTALLED_APPS += ('edraak_ratelimit',)
+
+    import edraak_ratelimit.helpers
+    AUTHENTICATION_BACKENDS = edraak_ratelimit.helpers.update_authentication_backends(AUTHENTICATION_BACKENDS)
+
+
+# Keep it in sync with {lms,cms}/envs/{test,aws}.py
+if FEATURES.get('EDRAAK_I18N_APP'):
+    # Common app, keep it in sync with the CMS
+    import edraak_i18n.helpers
+    INSTALLED_APPS += ('edraak_i18n',)
+    MIDDLEWARE_CLASSES = edraak_i18n.helpers.add_locale_middleware(MIDDLEWARE_CLASSES)
+
+
 ################ PUSH NOTIFICATIONS ###############
 
 PARSE_KEYS = AUTH_TOKENS.get("PARSE_KEYS", {})
@@ -452,6 +471,7 @@ OAUTH_OIDC_ISSUER = ENV_TOKENS['OAUTH_OIDC_ISSUER']
 if FEATURES.get('CUSTOM_COURSES_EDX'):
     INSTALLED_APPS += ('openedx.core.djangoapps.ccxcon',)
 
+
 # Partner support link for CMS footer
 PARTNER_SUPPORT_EMAIL = ENV_TOKENS.get('PARTNER_SUPPORT_EMAIL', PARTNER_SUPPORT_EMAIL)
```

## CMS devstack
```
diff --git a/cms/envs/devstack.py b/cms/envs/devstack.py
index 1003b4c..63f4cf8 100644
--- a/cms/envs/devstack.py
+++ b/cms/envs/devstack.py
@@ -120,6 +120,11 @@ SEARCH_ENGINE = "search.elastic.ElasticSearchEngine"
 ########################## Certificates Web/HTML View #######################
 FEATURES['CERTIFICATES_HTML_VIEW'] = True
 
+
+###################### Edraak Feature ######################
+FEATURES['EDRAAK_UNIVERSITY_APP'] = True
+
+
 ################################# DJANGO-REQUIRE ###############################
```

## CMS test env
```
diff --git a/cms/envs/test.py b/cms/envs/test.py
index 24b059c..0f17145 100644
--- a/cms/envs/test.py
+++ b/cms/envs/test.py
@@ -323,6 +323,23 @@ FEATURES['ENABLE_TEAMS'] = True
 # Dummy secret key for dev/test
 SECRET_KEY = '85920908f28904ed733fe576320db18cabd7b6cd'
 
+######### Edraak Apps #########
+
+# Keep in sync with {cms,lms}/envs/{test,aws}.py
+INSTALLED_APPS += ('edraak_ratelimit',)
+# Unlike the production apps, the AUTHENTICATION_BACKENDS is only enabled on per-test-case basis to avoid
+# unnecessary conflicts with edX tests.
+
+
+# Keep it in sync with {lms,cms}/envs/{test,aws}.py
+import edraak_i18n.helpers
+INSTALLED_APPS += (
+    'edraak_i18n',
+)
+
+MIDDLEWARE_CLASSES = edraak_i18n.helpers.add_locale_middleware(MIDDLEWARE_CLASSES)
+
+
 ######### custom courses #########
 INSTALLED_APPS += ('openedx.core.djangoapps.ccxcon',)
 FEATURES['CUSTOM_COURSES_EDX'] = True
@@ -330,6 +347,7 @@ FEATURES['CUSTOM_COURSES_EDX'] = True
 # API access management -- needed for simple-history to run.
 INSTALLED_APPS += ('openedx.core.djangoapps.api_admin',)
 
+
 # Set the default Oauth2 Provider Model so that migrations can run in
 # verbose mode
 OAUTH2_PROVIDER_APPLICATION_MODEL = 'oauth2_provider.Application'
```

## LMS aws envs
```
diff --git a/lms/envs/aws.py b/lms/envs/aws.py
index 986bbb0..f55e9fd 100644
--- a/lms/envs/aws.py
+++ b/lms/envs/aws.py
@@ -367,6 +367,7 @@ if FEATURES.get('AUTH_USE_CAS'):
             CAS_ATTRIBUTE_CALLBACK['function']
         )
 
+
 # Video Caching. Pairing country codes with CDN URLs.
 # Example: {'CN': 'http://api.xuetangx.com/edx/video?s3_url='}
 VIDEO_CDN_URL = ENV_TOKENS.get('VIDEO_CDN_URL', {})
@@ -606,6 +607,37 @@ FINANCIAL_REPORTS = ENV_TOKENS.get("FINANCIAL_REPORTS", FINANCIAL_REPORTS)
 # within the same S3 bucket.
 ORA2_FILE_PREFIX = ENV_TOKENS.get("ORA2_FILE_PREFIX", ORA2_FILE_PREFIX)
 
+
+################################ Edraak Apps ################################
+
+if FEATURES.get('EDRAAK_RATELIMIT_APP'):
+    # Keep in sync with {cms,lms}/envs/{test,aws}.py
+    INSTALLED_APPS += ('edraak_ratelimit',)
+
+    import edraak_ratelimit.helpers
+    AUTHENTICATION_BACKENDS = edraak_ratelimit.helpers.update_authentication_backends(AUTHENTICATION_BACKENDS)
+
+
+# Keep it in sync with {lms,cms}/envs/{test,aws}.py
+if FEATURES.get('EDRAAK_I18N_APP'):
+    # Common app, keep it in sync with the CMS
+    import edraak_i18n.helpers
+    INSTALLED_APPS += ('edraak_i18n',)
+    MIDDLEWARE_CLASSES = edraak_i18n.helpers.add_locale_middleware(MIDDLEWARE_CLASSES)
+
+
+if FEATURES.get('EDRAAK_UNIVERSITY_APP'):
+    INSTALLED_APPS += ('edraak_university',)
+
+
+if FEATURES.get('EDRAAK_FORUS_APP'):
+    INSTALLED_APPS += ('edraak_forus',)
+
+    # Set ForUs secret key and url
+    FORUS_AUTH_SECRET_KEY = AUTH_TOKENS.get("FORUS_AUTH_SECRET_KEY")
+    FORUS_BASE_URL = ENV_TOKENS.get("FORUS_BASE_URL")
+
+
 ##### ACCOUNT LOCKOUT DEFAULT PARAMETERS #####
 MAX_FAILED_LOGIN_ATTEMPTS_ALLOWED = ENV_TOKENS.get("MAX_FAILED_LOGIN_ATTEMPTS_ALLOWED", 5)
 MAX_FAILED_LOGIN_ATTEMPTS_LOCKOUT_PERIOD_SECS = ENV_TOKENS.get("MAX_FAILED_LOGIN_ATTEMPTS_LOCKOUT_PERIOD_SECS", 15 * 60)
```

## LMS common envs
```
diff --git a/lms/envs/common.py b/lms/envs/common.py
index f528150..394b985 100644
--- a/lms/envs/common.py
+++ b/lms/envs/common.py
@@ -1609,6 +1609,10 @@ PIPELINE_JS = {
         'source_filenames': incourse_reverify_js,
         'output_filename': 'js/incourse_reverify.js'
     },
+    'edraak-university': {
+        'source_filenames': ['js/vendor/jquery-data-tables.js', 'js/edraak-university/data-table-customizations.js'],
+        'output_filename': 'js/edraak-university.js'
+    },
     'ccx': {
         'source_filenames': ccx_js,
         'output_filename': 'js/ccx.js'
@@ -2632,14 +2636,47 @@ ANALYTICS_DASHBOARD_NAME = PLATFORM_NAME + " Insights"
 INVOICE_CORP_ADDRESS = "Please place your corporate address\nin this configuration"
 INVOICE_PAYMENT_INSTRUCTIONS = "This is where you can\nput directions on how people\nbuying registration codes"
 
+# Settings for django-countries
 # Country code overrides
-# Used by django-countries
 COUNTRIES_OVERRIDE = {
     # Taiwan is specifically not translated to avoid it being translated as "Taiwan (Province of China)"
-    "TW": "Taiwan",
+    # "TW": "Taiwan",   # Edraak (countries): We are not overriding Taiwan anymore, because we want it to be translated
     'XK': _('Kosovo'),
+    "IL": None,  # Edraak (countries): Excluding Israel from country list
+    "EH": None,  # Edraak (countries): Excluding Western Sahara from country list
 }
 
+
+# Show the Arabic countries first
+COUNTRIES_FIRST = [
+    'DZ',
+    'BH',
+    'KM',
+    'DJ',
+    'EG',
+    'IQ',
+    'JO',
+    'KW',
+    'LB',
+    'LY',
+    'MR',
+    'MA',
+    'OM',
+    'PS',
+    'QA',
+    'SA',
+    'SO',
+    'SD',
+    'SY',
+    'TN',
+    'AE',
+    'YE',
+]
+
+COUNTRIES_FIRST_SORT = True  # Since the order depends on the name after translation
+
+COUNTRIES_FIRST_BREAK = '--'
+
 # which access.py permission name to check in order to determine if a course is visible in
 # the course catalog. We default this to the legacy permission 'see_exists'.
 COURSE_CATALOG_VISIBILITY_PERMISSION = 'see_exists'

```

## LMS envs devstack
```
diff --git a/lms/envs/devstack.py b/lms/envs/devstack.py
index 13c5007..3be41a7 100644
--- a/lms/envs/devstack.py
+++ b/lms/envs/devstack.py
@@ -207,6 +207,13 @@ FEATURES['STORE_BILLING_INFO'] = True
 FEATURES['ENABLE_PAID_COURSE_REGISTRATION'] = True
 FEATURES['ENABLE_COSMETIC_DISPLAY_PRICE'] = True
 
+
+###################### Edraak Features ######################
+FEATURES['EDRAAK_UNIVERSITY_APP'] = True
+FEATURES['EDRAAK_UNIVERSITY_CSV_EXPORT'] = True
+FEATURES['EDRAAK_FORUS_APP'] = True
+
+
 ########################## Third Party Auth #######################
 
 if FEATURES.get('ENABLE_THIRD_PARTY_AUTH') and 'third_party_auth.dummy.DummyBackend' not in AUTHENTICATION_BACKENDS:
```

## LMS envs test
```
diff --git a/lms/envs/test.py b/lms/envs/test.py
index 51d4bf2..41d12e1 100644
--- a/lms/envs/test.py
+++ b/lms/envs/test.py
@@ -579,6 +579,33 @@ JWT_AUTH.update({
     'JWT_AUDIENCE': 'test-key',
 })
 
+######### Edraak Apps #########
+
+# Keep in sync with {cms,lms}/envs/{test,aws}.py
+INSTALLED_APPS += ('edraak_ratelimit',)
+# Unlike the production apps, the AUTHENTICATION_BACKENDS is only enabled on per-test-case basis to avoid
+# unnecessary conflicts with edX tests.
+
+# Keep it in sync with {lms,cms}/envs/{test,aws}.py
+import edraak_i18n.helpers
+INSTALLED_APPS += (
+    'edraak_i18n',
+)
+
+MIDDLEWARE_CLASSES = edraak_i18n.helpers.add_locale_middleware(MIDDLEWARE_CLASSES)
+
+FEATURES['EDRAAK_FORUS_APP'] = True
+INSTALLED_APPS += ('edraak_forus',)
+
+# Use dummy ForUs secret key
+FORUS_AUTH_SECRET_KEY = 'dummy_auth_secret_key'
+FORUS_BASE_URL = 'http://forus.jo'
+
+
+FEATURES['EDRAAK_UNIVERSITY_APP'] = True
+INSTALLED_APPS += ('edraak_university',)
+
+
 # Set the default Oauth2 Provider Model so that migrations can run in
 # verbose mode
 OAUTH2_PROVIDER_APPLICATION_MODEL = 'oauth2_provider.Application'
```

## LMS URLs
```
diff --git a/lms/urls.py b/lms/urls.py
index 0bbc0ec..5ff235f 100644
--- a/lms/urls.py
+++ b/lms/urls.py
@@ -136,6 +136,11 @@ else:
         url(r'^register$', 'student.views.register_user', name="register_user"),
     )
 
+if settings.FEATURES.get('EDRAAK_UNIVERSITY_APP'):
+    urlpatterns += (
+        url(r'^university/', include('edraak_university.urls', namespace='edraak_university')),
+    )
+
 if settings.FEATURES["ENABLE_MOBILE_REST_API"]:
     urlpatterns += (
         url(r'^api/mobile/v0.5/', include('mobile_api.urls')),
@@ -158,6 +163,11 @@ if settings.FEATURES["ENABLE_SYSADMIN_DASHBOARD"]:
         url(r'^sysadmin/', include('dashboard.sysadmin_urls')),
     )
 
+if settings.FEATURES.get("EDRAAK_FORUS_APP"):
+    urlpatterns += (
+        url(r'^forus/v1/', include('edraak_forus.urls', namespace='forus_v1')),
+    )
+
 urlpatterns += (
     url(r'^support/', include('support.urls', app_name="support", namespace='support')),
 )
```

## requirements
```
diff --git a/requirements/edx/base.txt b/requirements/edx/base.txt
index 603e8ab..2445f8f 100644
--- a/requirements/edx/base.txt
+++ b/requirements/edx/base.txt
@@ -14,9 +14,9 @@ cryptography==1.3.1
 cssselect==0.9.1
 dealer==2.0.4
 defusedxml==0.4.1
-django-babel-underscore==0.4.2
+django-babel-underscore==0.5.0  # Edraak: fix a bug in tests
 django-celery==3.1.16
-django-countries==3.3
+django-countries==4.4  # Edraak (countries): Include the COUNTRIES_FIRST_SORT
 django-extensions==1.5.9
 django-filter==0.11.0
 django-ipware==1.1.0
@@ -166,7 +166,8 @@ python-subunit==0.0.16
 pyquery==1.2.9
 radon==1.3.2
 selenium==2.53.1
-splinter==0.5.4
+# splinter==0.5.4  # Solve the `--no-sandbox` issue with lettuce.
+git+https://github.com/Edraak/splinter.git@0.5.4.1#egg=splinter==0.5.4.1
 testtools==0.9.34
 testfixtures==4.5.0
 nose-faulthandler==0.1
```

## Setup
```
diff --git a/setup.py b/setup.py
index 0ae21d6..98fe7d2 100644
--- a/setup.py
+++ b/setup.py
@@ -36,6 +36,7 @@ setup(
             "syllabus = lms.djangoapps.courseware.tabs:SyllabusTab",
             "teams = lms.djangoapps.teams.plugins:TeamsTab",
             "textbooks = lms.djangoapps.courseware.tabs:TextbookTabs",
+            "university_id = lms.djangoapps.edraak_university.tab:UniversityIDTab",
             "wiki = lms.djangoapps.course_wiki.tab:WikiTab",
         ],
         "openedx.user_partition_scheme": [

```