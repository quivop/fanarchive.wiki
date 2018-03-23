## Useful directories

### Template directory
These are all stored in `$project_root/archive/fanarchive/templates/fanarchive/`, where `$project_root` is the name of the folder you cloned the repository into. That currently defaults to `fanarchive`, by the way, so our files are indeed stored three fanarchives deep.

### Static files directory
These include CSS and JS files, and may or may not include site-specific images (those may end up in a separate `media` directory). For now, the path to them is `$project_root/archive/fanarchive/static/fanarchive/`, where, again, `$project_root` is the name of the folder you cloned the repository into.

### Data fixtures directory
These are all .json files that contain sample data for the archive to work with, including fake works, an admin superuser account, etc. The path to them is `$project_root/archive/fanarchive/fixtures/`, where `$project_root` is the name of the folder you cloned the repository into. The admin user account data is in `initial_admin_data.json`, by the way, if you want to look up their password. The fake works are currently in `fake_works_0.1.json`. 

To manually load the sample data into the db, you'll want to make sure you're in `$project_root/archive/` and do, in this order:  

1. `python manage.py loaddata fanarchive/fixtures/initial_admin_data.json`  
2. `python manage.py loaddata fanarchive/fixtures/fake_works.json`  
3. `python manage.py loaddata fanarchive/fixtures/fake_work_parts.json`  

Any .json file with the prefix `dump_` will be ignored by git for this project, so feel free to use `python manage.py dumpdata -o dump_filename.json --indent 4 fanarchive.ModelName` to dump out any test works or work parts that you've added. 


## How to branch
We're following [this branching model][branch model]. So if you want to work on, say, the default favicon for the site, you would first pull down the main repo with:

`git clone git@github.com:quivop/fanarchive.git`

Then go into the new `fanarchive` directory git created by default, and: 

`git checkout develop`

To start your new branch for favicon shennanigans, you'll do something like:

`git branch favicon-dev`
`git checkout favicon-dev`

Or, if you want to use a shortcut:

`git checkout -b favicon-dev`

Another way to do it would be, before you even check out the develop branch, `git checkout -b favicon-dev develop`, which creates a new `favicon-dev` branch based on the `develop` branch and checks it out.

Now, let's say that after much toil and back-breaking work, you decide that the new favicon.ico file in the [static files directory](#static-files-directory) is ready to go, and do a `git add .` and a `git commit` to stage the file and make your first commit to `favicon-dev`. A `git log` should show your commit at the top, and note that that's where your branch starts. What's next is to 

1. make sure your local branch `favicon-dev` is paired with a remote branch on the `fanarchive` repo, by doing:
`git remote add favicon-dev git@github.com:quivop/fanarchive.git`
2. set your newly created remote branch as the local branch's origin, AND push your changes, by doing:
`git push --set-upstream origin butts`

Then it's back to github.com to [create a new pull request][pull request] for your fabulous changes, where you make sure to request that `favicon-dev` be merged into `develop`, and not into `master`.

[branch model]: http://nvie.com/posts/a-successful-git-branching-model/ "Link to 'A Successful git branching model'"
[pull request]: https://github.com/quivop/fanarchive/compare?expand=1 "Create a new pull request on the fanarchive github repo"