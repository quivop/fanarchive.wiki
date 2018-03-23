Google doc with future release planning is [here](https://docs.google.com/document/d/14pjSNuRDa7kcnZXHL0lt2xcjkwJrX5Wh-MY6Uh5PKvs/edit?usp=sharing).

## 0.1.0 - initial development release

### 0.1.0 assumptions

- single archivist
- archiving several works
- wants to create, update and delete works
    - wants to create, update and delete work parts
- wants works to display in most-recent-first sort on either of:
    - archive home page
    - django install's home page
- works will only contain text

### 0.1.0 features
- single user
	- admin user with:
		- username
		- password
		- email (confirming / changing this will be a future release)
- admin user can create work
- admin user can edit work
- admin user can delete work
- admin user can access work
- site displays work list on homepage with a most-recently-created-first sort
- works have:
	- metadata
		- work title
		- work description
		- work creation date
	- work part
		- work part text
		- work foreign key (one work can have many work parts)
		- work part creation date 
- site has admin panel
	- archive settings page?
		- admin user can change site name (name used as site header)
		- admin user can change site url? <!-- out of scope? -->
	- user settings page?
		- change user password
	- work / work part editing pages?
- logged out user can view homepage, and it is displayed correctly.

### 0.1.0 workflows
TBA