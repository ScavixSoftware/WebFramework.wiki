
To get your website up and running there are few steps to be done:

First make sure you have `php` and `git` installed.
Then get your copy of the [scavix-wdf](https://github.com/ScavixSoftware/scavix-wdf) by cloning the repository
```bash
git clone https://github.com/ScavixSoftware/scavix-wdf.git
```

Start by letting WDF create an application stub for you
```bash
mkdir app
php scavix-wdf/cli.php create-app name=MyFirstApp root=app
```
This will create some folders and files inside the `app` folder.

Now you may try it out using the PHP embedded webserver
```bash
php -S localhost:8080 -t app/docroot
```
Just open your browser and point it to [http://localhost:8080](http://localhost:8080) and you will see a basic success page.
Of course you may want to setup a real webserver, we recommend apache2 for this.
If so make sure the docroot points to the folder `app/docroot` and it will work out of the box.
