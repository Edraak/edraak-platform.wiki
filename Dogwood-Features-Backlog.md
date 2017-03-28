*This draft was used to move the tasks to the Open edX project on Asana. It is not needed anymore.*

----

### account-settings
  - [ ] Removing this field because it's useless, according to QA  #ospr

### auth
  - [ ] Handle social login timeouts.  #ospr or #ignore
  - [ ] Increase the length of minimum password length #ospr ?
  - [ ] Opening Signup Terms of Service in a new tab.  #ospr

### bayt (ignore)
  - [x] Email verification if the user has a different email on Bayt.com.  #ignore
  - [x] Put certificate and share buttons in a specific page. #ignore

### calculator
  - [x] Calculator UI difficulit to access (cherry-pick)
  - [ ] Calculator UI mobile friendliness #ospr
  - [x] Fix multiple issues, https://github.com/Edraak/edx-platform/pull/153
  - [x] fix multiple isses, https://github.com/Edraak/edx-platform/pull/153

### certificates
  - [x] Refactored certificate user flow  #ignore
  - [ ] Support for Arabic and branded PDF certificates

### cherry pick
  - [x] Support filters in catalogue API

### cherry-pick
  - [ ] Change Final Check to Check #ignore for now
  - [x] Deprecate escaping in display_name_with_default
  - [x] Fix Beta Testers access courseware in self-paced courses ECOM-3612
  - [x] Fix studio stuck on loading issue: https://github.com/edx/edx-platform/pull/11509
  - [x] Increase IP-based rate-limit. Add admin panel for both account-based and IP-based.
  - [x] Modify CourseOverviews to create course image thumbnails.

### cherry-pick mobile
  - [x] Add filters support on course catalogue API

### cherry-picks
  - [x] Mobile app required cherry-picks

### config
  - [ ] Allow configuring CSRF cookie settings from the configuration repo
  - [ ] Allow defining admins as tuple
  - [x] suppress log messages on tests *use --nologcapture*
  - [ ] use platform-name instead of site-name (deprecated).  #ospr

### contact-us
  - [x] Implement edraak contact us module  #mktg-ignore

### copyright
  - [ ] Update copyright footer date dynamically  #ospr

### courses
  - [x] Hardcoded `AnonymousUser()` to hide unpublished courses always  #mktg-ignore

### courseware
  - [x] Control course image size (cherry-pick)
  - [ ] fetch prerequisites from marketing

### dashboard
  - [x] Deprecate escaping in display_name_with_default

### devstack
  - [x] Allow concise debug log on test failures.
  - [x] Allow concise test failure messages
  - [x] Fixed an issue with preview courses URL and ORA urls in devstack, to support subdomain  #ignore
  - [x] Use domains instead of ports.  #ignore

### discussion
  - [ ] Fixed the the file upload dialog in discussion  #ospr OR done?? not
  - [x] Remove Mustache usage from discussions (cherry-pick)
  - [x] Update discussion markdown editor add link and image modals (cherry-pick)

### edraak-api
  - [x] Extract courses from lms including an option to see hidden ones.  #ignore

### edraak-bayt
  - [x] Integrate Bayt  #bayt-ignore
  - [x] Integration with Bayt.com for publishing course completion certificates.  #bayt-ignore

### edraak-certificates
  - [x] issue edraak certificates  #duplicate
 
### edraak-config
  - [x] Allow local logging instead of syslog to run docker
  - [ ] allow configration to secure CSRF COOKIE to settings  #ospr ??
  - [ ] import admins as a tuple #ospr ??

### edraak-course-confirmation
  - [ ] track course confirmation code

### edraak-forus
  - [x] ForUs authentication module

### edraak-hotfix
  - [ ] Fixed unicode issue in certificate download

### edraak-i18n
  - [x] Allow edraak language change
  - [ ] hardcode edraak platform name in Arabic

### edraak-university
  - [x] Export university ID information in grade reports
  - [x] university student module

### university
  - [x] Add tab to the courseware
  - [x] Instructor management view
  - [x] Student view and admin panel
  - [x] Styles for the university ID pages
  - [x] student and admin view

### university ID
  - [x] Check university ID before continuing
  - [x] Validate university ID before continuing to course.


### edraak-url-rewrites
  - [ ] Rewrite arabic courses urls to SEO-friendly

### entrance exam
  - [ ] Translated the Entrance Exam section subtitle

### fix
  - [ ] Fix contact-us page URL in the email change confirmation message
  - [ ] Fix gettext string
  - [ ] Hide upload dialogue after error
  - [ ] fix certificate error on refresh
  - [ ] fix file upload dialogue, and unify style

### forum 
  - [ ] handle forum commentable id unicode issue (bug fix)  #ospr

### forus
  - [x] A custom authentication page for the ForUs users.
  - [x] A localized message (error and such) page for ForUs users.
  - [x] Mini-registration form for ForUs users for displaying the Terms of Use.
  - [x] Protect Edraak users from ForUs breaches
  - [x] Remove the word `error` from the ForUs message page.

### hack
  - [ ] Disabled the responsive in the LMS, because of edX responsive problems
  - [x] allow spaces in username
  - [x] re-write arabic urls  #duplicate

### hotfix
  - [ ] Increase the timeout to 20 to solve discussion server issue.

### i18n
  - [x] Allow arabic usernames
  - [ ] Allow single-click ar/en switching
  - [ ] Allow translating account settings messages for name and language proficiencies fields.
  - [ ] Allow uploading SRT files with Arabic names  #ospr
  - [ ] Custom Transifex repo
  - [ ] Force translating "Discussion"  #ospr
  - [ ] Include theme translations
  - [ ] Make Arabic language default
  - [ ] Prevent updating translations when there are uncommited git commits.
  - [ ] Provide more localized and helpful messages for signup fields.
  - [x] Support Unicode usernames (with spaces) in profile images API.
  - [x] Support unicode usernames in user_api.
  - [ ] Timed exam translations
  - [ ] Translatable bulk_email from Address based on platform`s default language  #ospr
  - [ ] Translate password reset email subject  #ospr ?
  - [x] Unicode usernames
  - [ ] translate entrance exam
  - [ ] translate proctored exam status
  - [ ] translate timed exam feature

### l10n
  - [ ] Show arabic countries first

### mathjax
  - [ ] Edraak MathJax configuration
  - [ ] Include the latest v2.6 MathJax to solve display issues.
  - [ ] Support rendering Arabic equations with Amiri font
  - [ ] Use Arabic-supported MathJax

### minor
  - [ ] Custom translation (Hiwar vs Manshour)

### misc-modules
  - [x] Handle edraak misc modules, edraak all courses page, bayt integration, check student grades. #ignore

### mobile
  - [x] Added pacing field Course API (cherry-pick)
  - [x] Added pacing fields to CourseOverview model. (cherry-pick)
  - [x] Course Blocks API: support for all blocks when no username (cherry-pick)
  - [x] Course overview modifications to support mobile app (cherry-pick)
  - [x] Don't renderAttrs unnecessarily (cherry-pick)
  - [x] Enable arabic users in mobile API
  - [ ] Extract course description page from marketing api
  - [x] Huge modifications on CourseOverview model to support mobile apps (cherry-pick)
  - [x] MA-1918 returning None for courses with no handouts (cherry-pick)
  - [x] Update Course Catalog API to support filters (cherry-pick)

### ora
  - [ ] Translations and fixups for ORA2 xblock

### post-registration
  - [ ] Alter post-registration email validation message  #ospr

### proctoring
  - [ ] Translations for the proctoring and entrance exam xblock

### RTL
Mostly all the issues below can be marked as #ospr 

  - [ ] Implement RTL for ul, ol elements
  - [ ] course calendar
  - [ ] fix rtl issue on forum new post button
  - [ ] markdown editor buttons rtl fix
  - [ ] Corrected the direction of forum reply button
  - [ ] Fixed RTL icon margin in the studio (cherry-pick)
  - [ ] Fixing Video Player and subtitles misplacement
  - [ ] Fixing x button alignement in discussion
  - [ ] Flipped the direction of the seq_module arrows
  - [ ] Group configuration

### search
  - [ ] disable courseware search

### self-paced
  - [x] Fix Beta Testers access courseware in self-paced courses ECOM-3612 (cherry-pick)

### sign-language
  - [ ] Although deprecated, we kept the course property for backward compatibility

### solar-energy
  - [ ] Remove english content from course solar energy 2 (hotfix)

### student-account
  - [x] Change password minimum length from 2 to 6  #duplicate

### studio
  - [ ] Disable "Create Course" double click.  #ospr
  - [ ] to show the save button on small screens for the TinyMCE editor (Hack)  #ospr ??

### templates
  - [x] Added log to the empty edraak-specific templates #ignore
  - [x] added logging to empty templates  #ignore

### theme
  - [ ] remove edx footer

### urls
  - [x] add urls to Edraak specific features

### user-accounts
  - [ ] Validate required extra fields in the account settings  #ospr

### ux
  - [ ] Add some space for the community TA label in the forum
  - [ ] Custom Edraak merketing site.
  - [ ] Custom Edraak theme.
  - [ ] Fixed the font-size of .posted-details in content-specific discussions
  - [ ] Fixing discussions widget form width.
  - [ ] Make the callout blue for updated posts (read, but with new comments)  #ospr ?
  - [ ] Update markdown editor, add link and image modals.
  - [ ] Use Edraak's of django-countries fork to support `COUNTRIES_FIRST_SORT`  #ospr
  - [ ] fix group heading padding in courseware sidebar
  - [x] fixed issues in calculator help  #duplicate
  - [ ] to clarify checking email for account validation

### video pipeline
  - [ ] Auto fill token
  - [ ] Auto-fill sane YouTube video titles

### video-player
  - [x] LMS: new UI for video player + AFontGarde iconfonts (cherry-pick)


### edx/Edraak features to keep in mind:
  - [ ] edx proctoring
  - [ ] edx entrance exam
  - [ ] edx ora

