# Open Source Pull Requests on the edX GitHub Organization
This is a list of pull requests lists that Edraak members have created to edX. This is useful to track duplicate PRs on both platforms.

## Pull Requests
This section is meant to both machine and human readable.

### Ahmed Jazzar
GitHub handle: `@ahmedaljazzar`
 * [Open](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+author%3Aahmedaljazzar+org%3Aedx)
 * [Merged](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Amerged+is%3Apr+author%3Aahmedaljazzar+org%3Aedx) +
 [#15623](https://github.com/edx/edx-platform/pull/15623).

### Omar Al-Ithawi
GitHub handle: `@OmarIthawi`
 * [Open](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+author%3AOmarIthawi+org%3Aedx)
 * [Merged](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Amerged+is%3Apr+author%3AOmarIthawi+org%3Aedx)

### Salah AlOmari
GitHub handle: `@Salomari1987`
 * [Open](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+author%3ASalomari1987+org%3Aedx)
 * [Merged](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Amerged+is%3Apr+author%3ASalomari1987+org%3Aedx)

## Duplicate PRs
Most of the time it takes weeks for small PRs to get merged at edX. While not very productive, this is OK most of the time. 

Sometimes, the PRs is needed urgently at Edraak, thus we create another pull request internally that is essentially a duplicate. 

The duplicate (internal) pull request should include a link to the other pull request and the label [`ospr-duplicate`](https://github.com/Edraak/edraak-platform/pulls?q=label%3Aospr-duplicate).

So far this has to be tracked manually, but [it could be automated](https://github.com/Edraak/repo-summary/issues/6).

### Problematic OSPRs
Bellow is a list of problematic PRs that I couldn't cherry-pick now in our repo:

 - [Translated "of" string in steps student training](https://github.com/edx/edx-ora2/pull/919)
 - [Use platform_name instead of site_name in password reset email](https://github.com/edx/edx-platform/pull/14845)
 - [Fixed milestone issues](https://github.com/edx/edx-platform/pull/15623)
 - [Unicode Usernames](https://github.com/edx/edx-platform/pull/14729)
 - [Unicode fixes for django_comment_client and request_cached decorator](https://github.com/edx/edx-platform/pull/14901)
