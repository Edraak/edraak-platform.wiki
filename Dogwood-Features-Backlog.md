### account-settings
  - [ ] Removing this field because it's useless, according to QA

### auth
  - [ ] Handle social login timeouts.
  - [ ] Increase the length of minimum password length
  - [ ] Opening Signup Terms of Service in a new tab.

### bayt
  - [ ] Email verification if the user has a different email on Bayt.com.
  - [ ] Put certificate and share buttons in a specific page.

### calculator
  - [ ] Calculator UI difficulit to access (cherry-pick)
  - [ ] Fix multiple issues, https://github.com/Edraak/edx-platform/pull/153
  - [x] fix multiple isses, https://github.com/Edraak/edx-platform/pull/153

### certificates
  - [ ] Refactored certificate user flow
  - [ ] Support for Arabic and branded PDF certificates

### cherry pick
  - [ ] Support filters in catalogue API

### cherry-pick
  - [x] Change Final Check to Check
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
  - [x] suppress log messages on tests
  - [ ] use platform-name instead of site-name (deprecated).  #ospr

### contact-us
  - [x] Implement edraak contact us module  #mktg-ignore

### copyright
  - [ ] Update copyright footer date dynamically  #ospr

### courses
  - [x] Hardcoded `AnonymousUser()` to hide unpublished courses always  #mktg-ignore  #here

### courseware
  - [ ] Control course image size (cherry-pick)
  - [ ] fetch prerequisites from marketing

### dashboard
  - [ ] Deprecate escaping in display_name_with_default

### devstack
  - [ ] Allow concise debug log on test failures.
  - [ ] Allow concise test failure messages
  - [ ] Fixed an issue with preview courses URL and ORA urls in devstack, to support subdomain
  - [ ] Use domains instead of ports.

### discussion
  - [ ] Fixed the the file upload dialog in discussion
  - [ ] Remove Mustache usage from discussions (cherry-pick)
  - [ ] Update discussion markdown editor add link and image modals (cherry-pick)

### edraak-api
  - [ ] Extract courses from lms including an option to see hidden ones.

### edraak-bayt
  - [ ] Integrate Bayt
  - [ ] Integration with Bayt.com for publishing course completion certificates.

### edraak-certificates
  - [ ] issue edraak certificates

### edraak-config
  - [ ] Allow local logging instead of syslog to run docker
  - [ ] allow configration to secure CSRF COOKIE to settings
  - [ ] import admins as a tuple

### edraak-course-confirmation
  - [ ] track course confirmation code

### edraak-forus
  - [ ] ForUs authentication module

### edraak-hotfix
  - [ ] Fixed unicode issue in certificate download

### edraak-i18n
  - [ ] Allow edraak language change
  - [ ] hardcode edraak platform name in Arabic

### edraak-university
  - [ ] Export university ID information in grade reports
  - [ ] university student module

### university
  - [ ] Add tab to the courseware
  - [ ] Instructor management view
  - [ ] Student view and admin panel
  - [ ] Styles for the university ID pages
  - [ ] student and admin view

### university ID
  - [ ] Check university ID before continuing
  - [ ] Validate university ID before continuing to course.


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
  - [ ] handle forum commentable id unicode issue (bug fix)

### forus
  - [ ] A custom authentication page for the ForUs users.
  - [ ] A localized message (error and such) page for ForUs users.
  - [ ] Mini-registration form for ForUs users for displaying the Terms of Use.
  - [ ] Protect Edraak users from ForUs breaches
  - [ ] Remove the word `error` from the ForUs message page.

### hack
  - [ ] Disabled the responsive in the LMS, because of edX responsive problems
  - [ ] allow spaces in username
  - [ ] re-write arabic urls

### hotfix
  - [ ] Increase the timeout to 20 to solve discussion server issue.

### i18n
  - [ ] Allow arabic usernames
  - [ ] Allow single-click ar/en switching
  - [ ] Allow translating account settings messages for name and language proficiencies fields.
  - [ ] Allow uploading SRT files with Arabic names
  - [ ] Custom Transifex repo
  - [ ] Force translating "Discussion
  - [ ] Include theme translations
  - [ ] Make Arabic language default
  - [ ] Prevent updating translations when there are uncommited git commits.
  - [ ] Provide more localized and helpful messages for signup fields.
  - [ ] Support Unicode usernames (with spaces) in profile images API.
  - [ ] Support unicode usernames in user_api.
  - [ ] Timed exam translations
  - [ ] Translatable bulk_email from Address based on platform`s default language
  - [ ] Translate password reset email subject
  - [ ] Unicode usernames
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
  - [ ] Handle edraak misc modules, edraak all courses page, bayt integration, check student grades.

### mobile
  - [ ] Added pacing field Course API (cherry-pick)
  - [ ] Added pacing fields to CourseOverview model. (cherry-pick)
  - [ ] Course Blocks API: support for all blocks when no username (cherry-pick)
  - [ ] Course overview modifications to support mobile app (cherry-pick)
  - [ ] Don't renderAttrs unnecessarily (cherry-pick)
  - [ ] Enable arabic users in mobile API
  - [ ] Extract course description page from marketing api
  - [ ] Huge modifications on CourseOverview model to support mobile apps (cherry-pick)
  - [ ] MA-1918 returning None for courses with no handouts (cherry-pick)
  - [ ] Update Course Catalog API to support filters (cherry-pick)

### ora
  - [ ] Translations and fixups for ORA2 xblock

### post-registration
  - [ ] Alter post-registration email validation message

### proctoring
  - [ ] Translations for the proctoring and entrance exam xblock

### RTL
  - [ ] Implement RTL for ul, ol elements
  - [ ] course calendar
  - [ ] fix rtl issue on forum new post button
  - [ ] markdown editor buttons rtl fix

### rtl
  - [ ] Corrected the direction of forum reply button
  - [ ] Fixed RTL icon margin in the studio (cherry-pick)
  - [ ] Fixing Video Player and subtitles misplacement
  - [ ] Fixing x button alignement in discussion
  - [ ] Flipped the direction of the seq_module arrows
  - [ ] Group configuration

### search
  - [ ] disable courseware search

### self-paced
  - [ ] Fix Beta Testers access courseware in self-paced courses ECOM-3612 (cherry-pick)

### sign-language
  - [ ] Although deprecated, we kept the course property for backward compatibility

### solar-energy
  - [ ] Remove english content from course solar energy 2 (hotfix)

### student-account
  - [ ] Change password minimum length from 2 to 6

### studio
  - [ ] Disable "Create Course" double click.
  - [ ] to show the save button on small screens for the TinyMCE editor (Hack)

### templates
  - [ ] Added log to the empty edraak-specific templates
  - [ ] added logging to empty templates

### theme
  - [ ] remove edx footer

### urls
  - [ ] add urls to Edraak specific features

### user-accounts
  - [ ] Validate required extra fields in the account settings

### ux
  - [ ] Add some space for the community TA label in the forum
  - [ ] Custom Edraak merketing site.
  - [ ] Custom Edraak theme.
  - [ ] Fixed the font-size of .posted-details in content-specific discussions
  - [ ] Fixing discussions widget form width.
  - [ ] Make the callout blue for updated posts (read, but with new comments)
  - [ ] Update markdown editor, add link and image modals.
  - [ ] Use Edraak's of django-countries fork to support `COUNTRIES_FIRST_SORT`
  - [ ] fix group heading padding in courseware sidebar
  - [ ] fixed issues in calculator help -->
  - [ ] to clarify checking email for account validation

### video pipeline
  - [ ] Auto fill token
  - [ ] Auto-fill sane YouTube video titles

### video-player
  - [ ] LMS: new UI for video player + AFontGarde iconfonts (cherry-pick)
