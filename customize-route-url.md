You will notice that the basic route for login is /xtra-login
In this section we can set the route that we want

Basic default:
- login - /xtra-login
- home - /xtra-home
- logout - /xtra-logout

We want to customize the route to be:
- login - /login
- home - /home
- logout - /logout

Go to you config file, placed in **config/xtra-framework.php**
If you cant find the config file, maybe you have not do the vendor:publish
```
php artisan vendor:publish --tag=xtra
```
Change the config "modules"
```
     "modules" => [
         "login" => "/login",
         "logout" => "/logout",
         "home" => "/home",
         
     ],
```
![Customize Basic URL](https://github.com/ali-irawan/xtra-wiki-images/blob/master/customize-basic-url.png)
