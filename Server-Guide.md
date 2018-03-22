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

## SSH onto the Production Server
1. Open terminal
2. ssh into the server
> `$ ssh <kaccount>@sga.marist.edu`
3. Password is your Marist password
4. Change directory to the sga web applications
> `$cd /data/sga_webapp/htdocs/`
5. Look at all the projects
> `$ ls`
6. Change directory into the pertinent project. Usually `sga-website`
> `$ cd sga-website`
