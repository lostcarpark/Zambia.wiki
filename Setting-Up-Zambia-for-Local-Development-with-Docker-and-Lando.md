# Setting Up Zambia for Local Development with Docker and Lando
## About Docker
Docker is a platform for running software in containers that are isolated from the host operating system. It allows all the software needed for a development to be set up without impacting other software that may be installed on your computer, making it easy for each project to have exactly the components it requires.
## About Lando
Lando is built on Docker, and makes it easy to set up the Docker environment required for a project, allowing complex setups to be created with a single command. It allows the developer to hide details that aren't needed while giving access to the full Docker build process when required.

## How to set up Zambia with Lando
### Step 1: Install Docker and Lando
The installation process for Docker and Lando is well documented, and varies according to operating system Please follow the install guide here: [https://docs.lando.dev/basics/installation.html](https://docs.lando.dev/basics/installation.html)

### Step 2: Get a GitHub Token
A GitHub token allows Lando to create a public key to access your source code on GitHub.

Assuming your aim is to work on Zambia Development, you're going to need your own fork of Zambia to check your changes in to, so go ahead and create that now. Go to the [olszowka/Zambia](https://github.com/olszowka/Zambia) project, click on the Fork icon and follow the instructions. You'll need to create a GitHub account if you haven't already got one.

Once you've done that, you'll need to create a GitHub token. On the user drop-down menu in the upper right corner of the GitHub site, select Settings, then select Developer Settings, and under this select Personal Access Tokens. Then select Generate New Token, give the token a name, set the expiration, and give it the following permissions: `repo`, `admin:public_key` and `user`. You can see a full guide on generating tokens here: [Creating Personal Access Tokens](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token).

Note the token has an expiry. However, the token is only used once to create the key on your Lando project, so once you create your Lando project and corresponding public key, the token is no longer needed. Therefore, you don't need to worry about creating a token with a short expiration. In most cases 1 day or 1 week will be quite sufficient. 

Copy the generated token.

### Step 3: Create Your Lando Project

This is where the magic happens.

First, you need somewhere to put your project. Personally I have a `Development` folder in my home directory, and I put Lando projects in a `lando` directory under it. You should create a directory for your Zambia project.

```
cd ~/Development/lando
mkdir zambia
cd zambia
```
Next you need to run the `lando init` command to create your project. In Linux (and I think MacOS), you can use backslashes to split your command over multiple lines, which makes it more readable. I think on Windows it needs to be all on one line. I find it easiest to prepare the command in a text editor, then copy it into the shell window. Here's the command I used (you'll need to change `lostcarpark` to your GitHub username):
```
lando init \
  --source github \
  --github-auth "ghp_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX" \
  --remote-url git@github.com:lostcarpark/Zambia.git \
  --recipe lemp \
  --webroot webpages \
  --name Zambia
```
Insert your GitHub token in the `--github-auth` line above. This will create the project using the Nginx webserver. If you prefer Apache, change the `--recipe` parameter from `lemp` to `lamp`.

### Step 4: Tweak Your Lando File
Lando stores information about your project in a file called `.lando.yml`. The initial file is somewhat minimal:
```
name: zambia
recipe: lemp
config:
  webroot: webpages
```
You can find out the current settings your project is using by entering the command `lando info`. Let's see what it tells us:
```
$ lando info
[ { service: 'appserver_nginx',
    urls: [ 'http://zambia.lndo.site:8000/', 'https://zambia.lndo.site/' ],
    type: 'nginx',
    healthy: true,
    managed: true,
    webroot: 'webpages',
    config: { vhosts: '/home/james/.lando/config/php/default-ssl.conf.tpl' },
    version: '1.17',
    meUser: 'www-data',
    hasCerts: true,
    hostnames: [ 'appserver_nginx.zambia.internal' ] },
  { service: 'appserver',
    urls: [],
    type: 'php',
    healthy: true,
    via: 'nginx',
    served_by: 'appserver_nginx',
    webroot: 'webpages',
    config: {},
    version: '7.3',
    meUser: 'www-data',
    hasCerts: false,
    hostnames: [ 'appserver.zambia.internal' ] },
  { service: 'database',
    urls: [],
    type: 'mysql',
    healthy: true,
    internal_connection: { host: 'database', port: '3306' },
    external_connection: { host: '127.0.0.1', port: true },
    healthcheck: 'bash -c "[ -f /bitnami/mysql/.mysql_initialized ]"',
    creds: { database: 'lemp', password: 'lemp', user: 'lemp' },
    config: {},
    version: '5.7',
    meUser: 'www-data',
    hasCerts: false,
    hostnames: [ 'database.zambia.internal' ] } ]
```
Suppose we want PHP 7.4 instead of 7.3, and MariaDB instead of MySQL? Well we can change that in our Lando file. Just edit `.lando.yml` and add the following lines to the config section:
```
  php: 7.4
  database: mariadb
```
For Zambia, we need to add the XSL module to PHP. To do this, we need to add a new `services` section to the Lando file. This will tell Lando to build a custom version of PHP when we rebuild our project. This can take a couple of minutes, but fortunately we shouldn't need to rebuild too often. The new section should look like this:
```
services:
  appserver:
    build_as_root:
      - apt update -y
      - apt install libxslt1-dev -y
      - docker-php-ext-install xsl
```
Finally, we're going to want to enable debugging. This will allow various debugging functions, but most useful is the ability to step through code in our editor. To do this we add a new line to the `config` section of our Lando file.
```
  xdebug: true
```
When we're done, the whole `.lando.yml` file should look like this:
```
name: zambia
recipe: lemp
config:
  webroot: webpages
  php: 7.4
  database: mariadb
  xdebug: true
services:
  appserver:
    build_as_root:
      - apt update -y
      - apt install libxslt1-dev -y
      - docker-php-ext-install xsl
```
There are many other setting you can enter in this file to tweak your Lando environment. And many recipies that get you going quickly for specific projects.

To make these changes take effect, run the command `lando rebuild`. This will rebuild the environment your project runs in, but it won't lose any data, so you can run it any time you need to change the environment.

### Step 5: Start Your Lando Project
So far we've built the Lando environment, but nothing is running yet. To get it to run, we need to use the following command:
```
lando start
```
Lando will go through its start up process and if all goes well, will display the URL you can access it through.

So we're ready to go? Not so fast! We still have an empty database we need to populate.

### Step 6: Set Up Your Database
Although you could access the database with the `mysql` command, you would need to enter username and password details. You do still need to tell it the database name, which defaults to either `lemp` or `lamp`, depending on which recipe you started from. The `lando mysql` command takes care of all of that for you.

To initialise your database with the sample database, use the following command:
```
lando mysql lemp < Install/SampleDbase.dump
```

### Step 7: Set Up Zambia Config
Zambia needs a config file called `db_names.php`. Ideally, this should be in the project root rather than the `webpages` directory. There is an example file provided. You can copy this to the root with the following command:
```
cp webpages/db_name_sample.php db_name.php
```
Then edit this and update the database settings (you can get them by typing `lando info`):
```
define("DBHOSTNAME", "database");
define("DBUSERID", "lemp");
define("DBPASSWORD", "lemp");
define("DBDB", "lemp");
```
You should also set up your timezone. For development, you can just leave the database on SYSTEM and set your local PHP timezone.
```
define("PHP_DEFAULT_TIMEZONE", "UTC"); // must be valid argument to php date_default_timezone_set()  Should correspond with DB configuration
define("DB_DEFAULT_TIMEZONE", "SYSTEM"); // must be valid argument to set time_zone,  Should correspond with PHP configuration
```

### Step 8: Set Up Initial Zambia User
If you are integrating with a registration system, you might want to use your registration system to set up users, but for general development you can use the `add_zambia_users.php` script in the scripts directory.

Copy the `add_user_sample_input.csv` to `add_me.csv` and edit to enter a sample user. Then run the following:
```
cd scripts
lando php add_zambia_users.php add_me.csv
```

### Step 9: Log in to Zambia
After all that, you've probably forgotten your site URL. To see it again, enter `lando info`.

Open one of the URLs shown.

You should now get the Zambia login page.

### Step 10: Enable debugging in VSCode
You now have a working application, but there are a few more steps to add the ability to trace code in your editor, which makes development a lot easier. The exact steps depend on your editor, and most are documented on the Lando help pages.

This guide gives clear instructions on how to set up debugging with VSCode, which is free and has become a great editor for PHP: [Using Lando with VSCode](https://docs.lando.dev/guides/lando-with-vscode.html#getting-started)