# Requirements

Before performing setup, you should familiarize yourself with Aldebaran's requirements as well as the tools you will need for setup.

For a web host, you will require:

- PHP 8.1 (Current version as of the time of writing)
- MySQL (or equivalent)
- SSH Access

If you run Aldebaran on your own machine/locally, you will not need SSH access. You will, however, still need the rest of the requirements. You will also not be able to access your site except via your local network (Wi-Fi, etc.)

Note that the instructions for the local portions of setup assume a Windows environment; abbreviated personal notes can be found [here](https://gist.github.com/itinerare/42baa02dd076091db4525d664013f173) for setup on Ubuntu 21.10 locally/on a live server and further assistance is available upon request.

## Software

For either local or web hosting, you will need:
- A git client. [Sourcetree](https://www.sourcetreeapp.com/) (and specifically version [3.3.8](https://product-downloads.atlassian.com/software/sourcetree/windows/ga/SourceTreeSetup-3.3.8.exe)) is recommended for those new to git, but which one you use does not matter so long as you use one. **You must use git or no support will be provided regarding updates, etc.**
- A text editor ([Visual Studio Code](https://code.visualstudio.com/) is recommended)
- A command line programm (for your computer. On windows, this is Command Prompt or Powershell)

If installing locally:

- [XAMPP](https://www.apachefriends.org/index.html) (if using Windows)

If installing on a web host:

- [PuTTY](https://www.putty.org/) (if using Windows): this allows you to SSH into your web server
- An FTP client. On Windows, [WinSCP](https://winscp.net/eng/index.php) is recommended (it can import settings from PuTTY as well)

# Setup

## Preface

There are three main steps to setting up your own Aldebaran site. These are:

1. Obtaining and setting up the files and server (for web hosting)
2. Setting up the database and basic site settings and information
3. Configuring the site

## Obtaining Files

Before anything else, obtain a copy of Aldebaran. Via your git client, clone the repository. 

In Sourcetree, for instance, File > Clone/New or adding a new tab will bring you to the clone interface. Paste `https://github.com/itinerare/Aldebaran.git` into the "Source Path/URL" box, then click "Clone".

Note: it's recommended that you ensure your local branch is named `main` regardless of if you are using the `develop` or a pre-release version, etc. The commands listed in this guide operate under the assumption that this is the case.

# Local Setup

Note that these instructions are tailored for Windows; I cannot provide support for Mac and there are already tutorials on setting up web server software on different Linux distributions.

### Installing XAMPP

Start the installation process. You may be warned not to install XAMPP in Program Files; it should not be an issue provided you install it elsewhere.

You will be asked what software you want to install; the required components are:

- Apache
- MySQL
- PHP
- phpMyAdmin

After this, complete the installation.

(OPTIONAL) To make starting your server easier, consider enabling MySQL and Apache to either:

- Start as a service (requires running XAMPP in administrator mode), or
- Start as soon as XAMPP is opened.

You can do the latter by going into config (in the upper right-hand corner of the XAMPP control panel) and selecting Apache and MySQL under autostart of modules.

### Installing Packages

Packages for this project are installed through Composer, which can be downloaded [here](https://getcomposer.org/download/). 

When installing composer, it's recommended to do so for all users. Additionally, if prompted to add PHP to your path, **do so**; this is immporting for running commands later. Do not select developer mode, and you can also skip the proxy URL.

At this point, it's recommended that you open the folder you cloned Aldebaran to in Visual Studio Code, or VSC. Once you've done so, click "Terminal > New Terminal" to open a new terminal in the folder.

Run
```
composer install
```

### Database Setup

While packages install, if you have not already, start Apache and MySql via the XAMPP control panel, then go to http://localhost/phpmyadmin in your browser.

(Note the link may be http://localhost:8080 or another port if you have changed your port. If you haven’t or don’t know what port you’re using, localhost will work fine.)

Create a new database by clicking "New" in the phpMyAdmin sidebar.

### .env Setup

The site requires a file named .env to be placed in the root directory (`www`). Either:

- Create this file, or
- Make a copy of the included .env.example, renaming it to .env and customizing it

with the following contents/filling out the fields as noted (avoid using spaces in names):

```
APP_NAME=site_name_with_no_spaces
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

CONTACT_ADDRESS=your_contact_address@site-name.com

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DRIVER=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_DRIVER=smtp
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
MAIL_FROM_ADDRESS=noreply@site-name.com
MAIL_FROM_NAME=mail_sender_name

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

Leave `APP_KEY` blank; it will be generated later.

For mail (optional, currently only used for new commission request notifications), you may use any service you like; for a something small-scale like this, however, you may simply want to use a Gmail account. If so, fill out that portion of the .env file like so:

```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.googlemail.com
MAIL_PORT=465
MAIL_USERNAME=ENTER_YOUR_EMAIL_ADDRESS
MAIL_PASSWORD=ENTER_YOUR_GMAIL_PASSWORD
MAIL_ENCRYPTION=ssl
```

If you have 2FA enabled for the account, you will need to generate an [app-specific password](https://myaccount.google.com/apppasswords) for the purpose. Note that this method **does** work locally; mail services may not. You will also need to ensure that SMTP is enabled for the Gmail account.

### Setup Commands

Once you have completed the above steps and ensured composer has finished installing packages, run the commands to populate the database structure and insert some basic required data.

Run the following, letting each complete before the next one:

```
php artisan key:generate 
php artisan migrate
```

This will generate the app key (used for encryption) and create the database tables the site will use to store data.

Then, run the following command:

```
php artisan setup-aldebaran
```

This will perform the remainder of basic setup. At the end, it will prompt you for the creation of the admin account, which will have access to all site data. You can run this command again or run `php artisan setup-admin-user` directly to change the email address and password of the account.

### Accessing the Site

You now have two options for accessing your local site:

- Editing your Document Root

This is recommended if you are only working on one project (in this case, Aldebaran), as you can set it up initially and then have it just work.

- Using `php artisan serve`

This is recommended if you work on multiple projects, as it makes it much easier to switch between them on the fly without having to make config edits...
And/or if you have other things you host locally via XAMPP, as editing your document root will disrupt access to them.
However, you must run the command each time you wish to access your local site.

#### Editing your Document Root

Open XAMPP and stop your Apache service. Click the "Config" button on the Apache row and select `Apache (httpd.conf)`. It will open a text document. 

Search for `DocumentRoot`; by default, it will lead to `C:\XAMPP` or similar. Change both to the public folder in your Aldebaran directory.

Once done, save, and start Apache. If successful, you should be able to access the site!

#### Using `serve`

If you work on multiple projects or have difficulty with the above method, you can run a Laravel development server by using the `php artisan serve` command in your Lorekeeper directory like any other `php artisan` command. By default this command starts a development server on http://127.0.0.1:8000, but this can be configured using the following options:

```
--port=PORT HERE 
--host=IP HERE
```

At this point, you should be able to log into the site with the admin account. Before adding data to the site, it is recommended you configure it as desired. See [Configuration](#configuration) for more information.

# Server Setup

Before setting up on a server, you will need:
- A domain name (I personally recommend [Google Domains](https://domains.google.com) if available in your region)
- Hosting that fulfills the [requirements](#requirements)
   - [Dreamhost](https://www.dreamhost.com/) is used as the example, as well as some of their documentation for setup; it is a less hands-on but more expensive option
   - [DigitalOcean](https://www.digitalocean.com) is another more hands-on but cheaper option; see the information re setup on Ubuntu 22.04 [here](https://gist.github.com/itinerare/42baa02dd076091db4525d664013f173) if you wish to go this route, as well as DigitalOcean's own documentation which is robust

(Windows) If you have not already, download [PuTTY](https://www.putty.org/) and set it up (see instructions [here](https://help.dreamhost.com/hc/en-us/articles/215464538-How-do-I-configure-PuTTY-))

(Mac/Linux) If you have not already, install and configure [openSSH](https://www.openssh.com) instead (see instructions [here](https://docs.digitalocean.com/products/droplets/how-to/add-ssh-keys/create-with-openssh/) for creating keys. The command `ssh-copy-id` can be used to transfer a created key to a server, as outlined [here](https://docs.digitalocean.com/products/droplets/how-to/add-ssh-keys/to-existing-droplet/))

Set up the domain name so it points to your server. How to do this depends on where your domain name is registered, so check the instructions they should have provided.

Next, connect to your server via SSH using your client (PuTTY on Windows/Terminal on Mac). [Here](https://help.dreamhost.com/hc/en-us/articles/216041267) are Dreamhost's instructions on how to do this.

Now, you'll set up the directory you'll put the files in.

```
cd ~
```

Make a directory for your site. In this example I'll use `site-name.com`, so replace that with your site name. It's recommended you use this convention in case you need support, but not required.

```
mkdir site-name.com
cd site-name.com
```

Next, make a directory called `www`, go in, and `git init` it. The following command will do all of these actions in sequence for ease of use.

```
mkdir www && cd www && git init
```

Go back out, make a second directory named `site_hub.git`, and init it as a bare repository.

```
cd .. && mkdir site_hub.git && cd site_hub.git && git --bare init
```

Go to your git client and add site_hub.git as a remote (via the "Settings" button). The address is similar to your SSH address but points directly to the folder, something like `ssh://username@host.com/~/site-name.com/site_hub.git`.

If successful, push the code to the remote. In Sourcetree, right click on the remote, choose to push, select the main branch and click OK.

Back in the SSH client, we'll add `site_hub.git` as a remote for `www`.

```
cd ../www && git remote add hub ../site_hub.git
```

At this point if you enter `git remote show hub`, you should see something like

```
* remote hub
   URL: /home/your_username/site-name.com/site_hub.git
```

Run git pull.

```
git pull hub main
```

Wait for it to finish running, and if it looks like nothing went wrong, enter `ls` and see that there are files inside the directory.

## Git Hooks

If everything looks good, we'll set up git hooks so that updating the site is as easy as pushing a button.

Continue by entering

```
cd .git/hooks
nano post-commit
```

This will bring up a blank text editor. Enter the following text:

```
#!/bin/sh
 
 echo
 echo "**** Pushing changes to Hub [Prime's post-commit hook]"
 echo
 
 git push hub
```

To save the file, enter in order: Ctrl + X, y, enter.

Then, change the permissions on the file:

```
chmod +x post-commit
```

Also add a hook in site_hub.git, like so:

```
cd ../../../site_hub.git/hooks
nano post-update
```

The contents of this file (note the directory name you have to edit below!):

```
#!/bin/sh
 
 echo
 echo "**** Pulling changes into Prime [Hub's post-update hook]"
 echo
 
 cd $HOME/site-name.com/www || exit
 unset GIT_DIR
 git pull hub main
 
 exec git-update-server-info
```

Once again: Ctrl + X, y, enter.

And again, change the permissions on the file:

```
chmod +x post-update
```

You can now test the hooks by modifying something harmless on your local copy (such as a comment, or adding small text file) and commit/pushing the change to the server.

If set up correctly, the output log should display the message you wrote in post-update and show that the file was updated without errors.

For a small but important tweak, change the origin of your repository to point to the new site.

1. Checkout the site's main branch.
2. Rename the old origin branch.
3. Change the site's main branch to origin.

In the future, you (and other users who have access to the repository) can simply push new changes to the code through your git client at the click of a button. This is very important primarily for updates!

## Site Setup

Update your domain to point to the www/public folder.

For DreamHost users, this is under Manage Domains > Edit > Web directory. The page may take a few hours to update, and display an error if you have not completely finished the setup yet (this is normal).

### Installing Packages

Packages for this project are installed through Composer.

Instructions for installing Composer on your server are [here](https://help.dreamhost.com/hc/en-us/articles/214899037). I recommend following the global instructions. If you follow the local setup, place composer.phar in the `www` directory, and note that you will need to run commands using `php composer.phar` rather than just `composer`.

Additionally, if you're using DreamHost, you will want to change the default PHP version for convenience. See [here](https://help.dreamhost.com/hc/en-us/articles/214202148) for instructions.

Once you've installed composer, navigate to the `www` directory and run `composer install` (or `php composer.phar install`).

```
cd ~/site-name.com/www
composer install
```

Let it finish running; it may take a short while.

### Database Setup

If you're not on DreamHost:

This is easiest through phpMyAdmin, so navigate to your site's phpMyAdmin in your browser.

Click on "Databases" in the top bar, and add a database - it can be called anything you like.

If you're on DreamHost, go to the control panel to set up a database. Be sure to choose names and a password that cannot be easily guessed and note them down! You will need the **database name**, **database user** (the New Username field) and **database user password** (the New Password field) later. The hostname can be used to access PHPMyAdmin - note this down as well.

### .env Setup

The site requires a file named .env to be placed in the root directory (`www`). Working locally, either:

- Create this file, or
- Make a copy of the included .env.example, renaming it to .env and customizing it

with the following contents/filling out the fields as noted (avoid using spaces in names):

```
APP_NAME=site_name_with_no_spaces
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=http://site-name.com

CONTACT_ADDRESS=your_contact_address@site-name.com
 
LOG_CHANNEL=stack
DB_CONNECTION=mysql
DB_HOST=your_database_hostname
DB_PORT=3306
DB_DATABASE=your_server_database_name
DB_USERNAME=your_server_database_user_name
DB_PASSWORD=your_server_database_user_password

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DRIVER=local
QUEUE_CONNECTION=database
SESSION_DRIVER=file
SESSION_LIFETIME=120

MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_DRIVER=smtp
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
MAIL_FROM_ADDRESS=noreply@site-name.com
MAIL_FROM_NAME=mail_sender_name

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

Leave `APP_KEY` blank; it will be generated later.

#### Mail Setup (Optional)

For mail (optional, currently used for new commission request notifications and mailing lists), you may use any service you like; for a something small-scale like this, however, you may simply want to use a Gmail account or other provider which allows sending emails via SMTP. If so, fill out that portion of the .env file like so:

```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.googlemail.com
MAIL_PORT=465
MAIL_USERNAME=ENTER_YOUR_EMAIL_ADDRESS
MAIL_PASSWORD=ENTER_YOUR_GMAIL_PASSWORD
MAIL_ENCRYPTION=ssl
```

If you have 2FA enabled for the account, you will need to generate an [app-specific password](https://myaccount.google.com/apppasswords) for the purpose. You will also need to ensure that SMTP is enabled for the Gmail account.

If making use of mailing lists, it's **highly recommended** to set up basic queue handling. For more information, see [Queue Setup](Queue-Setup.md).

#### ReCaptcha Setup (Optional)

If using ReCaptcha, you will need to obtain secret and site keys from Google [here](https://www.google.com/recaptcha/admin). You will need to use the **v3** version. 

Add the following to your .env file, substituting in your site key and secret:

```
RECAPTCHAV3_SITEKEY=
RECAPTCHAV3_SECRET=
```

#### Thum.io Setup (Optional)

Your ID and key can be obtained by signing up [here](https://www.thum.io), navigating to [keys](https://www.thum.io/admin/keys), and creating a key using "MD5 (Most Secure)". You will need to provide a "password" for the secret key; it's recommended to make this a strong, random password in its own right.

Add the following to your .env file, substituting in the relevant information:

```
THUM_IO_ID=(Key ID)
THUM_IO_KEY=(Secret Key)
```

#### Backup Configuration (Optional)

Add the following to your .env file, substituting in the relevant information (key ID and secret key):

```
BACKUP_NOTIFICATION_ADDRESS=(email address. can leave out and specify directly in config file if desired)
BACKUP_ARCHIVE_PASSWORD=(optional, but recommended; a strong password (careful of special symbols that may cause issues!) that enables encryption of backups. some server environments may not support encryption effectively (i.e. worked in local testing but not on DH) however)
DROPBOX_TOKEN=(only required for Dropbox support)
``` 

#### Dropbox Setup (Optional)

To get an access token, you'll need to create a Dropbox app [here](https://www.dropbox.com/developers/apps). Once you've logged in and clicked the "Create App" button:

- Choose "Scoped Access"
- Choose "App Folder"
- Give it a unique and descriptive name; you can use this one app for multiple sites/backups if you wish, so you may want this to be fairly general
- Create the app

This will make an app "in development" of which you are the sole user. You can leave this as-is in perpetuity. Once the app itself is created, navigate to the "permissions" tab, and check:

- files.metadata.write
- files.metadata.read
- files.content.write
- files.content.read

and save these permissions. This is necessary for the app to read and write backups in its folder. Next, navigate back to the settings tab.

- Under "Access Token Expiration", select "No expiration"
- Click "Generate" under "Generated access token"

This access token is what you'll use to connect your site to Dropbox.

Once you are finished setting up your .env file, use an FTP client (WinSCP if following the recommendations) to upload this file to the `www` directory of your site. **Note that this is the only file that should be added or modified this way; all other files must be modified locally and pushed to the server with git.**

You can also edit the .env file directly on the server by using `nano .env` in your SSH client.

#### Stripe Integration Setup (Optional)
See [Stripe Setup](Stripe-Setup.md).

#### PayPal Integration Setup (Optional)
See [PayPal Setup](PayPal-Setup.md).

### Setup Commands

Now that the files are in place, run the commands to populate the database structure and insert some basic required data.

Run the following, letting each complete before the next one:

```
php artisan key:generate 
php artisan migrate
```

This will generate the app key (used for encryption) and create the database tables the site will use to store data.

Then, run the following command:

```
php artisan setup-aldebaran
```

This will perform the remainder of basic setup. At the end, it will prompt you for the creation of the admin account, which will have access to all site data. You can run this command again or run `php artisan setup-admin-user` directly to change the email address and password of the account.

At this point, you should be able to log into the site with the admin account. Before adding data to the site, it is recommended you configure it as desired.

# Configuration

In your local copy, open up config/app.php in your text editor of choice. The code is commented in detail, so you can read and modify the config as you need. Most settings do not need to be touched since you wrote them in .env, but you may want to edit the timezone to match your own. Note that this must be a PHP-supported time zone-- see [here](https://www.php.net/manual/en/timezones.php) for a list.

It's recommended at this point that you go through `config/aldebaran/settings.php` and modify it as desired.

If using the commission-related components, it is also recommended that you go through `config/aldebaran/commissions.php` and modify it as desired.

In your Git client, choose the modified files, commit and push them (important: to your server, not GitHub!) with a helpful message. If the hooks have been set up correctly, you should see the effects on the live site after it's done. If not, and there were no errors, you may need to run `php artisan config:clear` in your SSH client.

## Site Data

You can now start editing site data! All changes on the live site will only stay on the live site, and all local changes will only remain local.

Log in as the admin user (click the crown in the navigation bar) and go to the admin panel (again, click the crown). The first things you may want to edit are:

- Site settings
- Pages (Privacy Policy, About, etc.)
- Site images (Upload logo/meta tag image, watermark, etc.)

As for setting up and editing site data, you may want to edit the following, in rough order:

- Set up 2FA in account settings
- Add project(s) for putting pieces in
- Add tag(s) for pieces
- Add media & programs if desired
- If using commission-related functions:
   - Add a commission class
   - Add at least one commission category
   - Add commission type(s)

From there you can begin adding pieces, changelog entries, etc. as desired!