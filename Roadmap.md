Where are we going?

NB The roadmap planning document can be found [on gdocs][gdocs-url]. Comments are enabled.

[gdocs-url]: https://docs.google.com/document/d/14pjSNuRDa7kcnZXHL0lt2xcjkwJrX5Wh-MY6Uh5PKvs/edit#

## Table of Contents

- [0.1](#01-release)
- [0.2](#02-release)
- [0.3](#03-release)


### 0.1 release

  - One admin-user. Can post & edit works, change password, and change basic site settings.
  - See [specs](https://github.com/quivop/fanarchive/wiki/Detailed-specs%7CDetailed) or the 0.1 label in the issue tracker.

### 0.2 release

Introduces multiple user accounts; user management tools;
internationalization; chaptering of works.

- Multiple user accounts
      - Pseuds
      - Anonymous creators
- User account management
      - Change password and change email address
      - Manage pseuds
- User management tools
  - Ban user by username
  - Suspend user account for x amount of time (user account still exists but is inaccessible to user)
  - Delete user's work
  - Toggle on and off allowing pseuds and anonymous user posting


- Multiple levels of user roles:
  - Site admin
      - Can manage site
      - Can manage users
      - Can’t post works or perform usual user tasks
  - Moderator
      - Can manage users
      - Can’t post works or perform usual user tasks
      - Regular user
      - Can post works and perform usual user tasks only
- Chapter option for works
- Internationalization
  - Support non-Roman characters (Unicode UTF-8)
  - Mark what language a work is in
  - Support linking a translation to the work it is a translation of (cf “inspired by”)
  - Framework for translating site text

### 0.3 release

*Proposed:*

- Module management page for site admin to add optional modules
- Rich text editor
- Support for non-text works
    - Multimedia embedding of (externally hosted) images, popular audio and video sites
    - Identify work type: text, video, audio, images, multimedia
- Static site pages created by admin (e.g. for rules, TOS, FAQs, walkthroughs, other documentation).
