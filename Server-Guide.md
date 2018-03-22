## SSH onto Development Server

1. Open terminal
2. ssh into the server
> `$ ssh <kaccount>@sga.dev.it.marist.edu`
3. Password is your Marist password
4. Change directory to the sga web applications
> `$ cd /data/sga_webapp/htdocs/`
5. Look at all the projects
> `$ ls`
6. Change directory into the pertinent project. Usually `sga-website`
> `$ cd sga-website`

### Update the sga website
1. Check the git status
> `$ git status`
2. Pull from development
> `$ git pull origin development`
3. Enter your github credentials
4. Make sure if you want to migrate that you're careful not to migrate everything
> `$ php artisan migrate`
5. If there's an error, try
> `$ composer update`

## Making Changes on the Production Server
1. Follow steps 1-3 from updating on the development server
2. Always deploy to [staging](sga.staging.it.marist.edu) FIRST never the other way around
> `$cd /data/sga_webapp/htdocs/test/`
3. Look at all the projects
> `$ ls`
4. Change directory into the pertinent project. Usually `sga-website`
> `$ cd sga-website`
5. Check the status
> `git status`
6. If you have a new release branch then check out the branch
> `git checkout -b release-branch-name`
7. In both cases pull from the current release branch
> `git pull origin current-release-branch`
8. Depending on the changes you may need to run a 
> `composer update`
9. After doing these changes on [staging](sga.staging.it.marist.edu) do a quick test then repeat the same steps in production
> `cd /data/sga_webpapps/htdocs/` 
 

