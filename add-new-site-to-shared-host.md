# Add second site to shared host

## Step 1 : Add the domain on your webhost's server

Log into your host's cPanel and find `Addon Domains`

Enter the domain name (with TLD). Example: `newdomain.com`

![](images/addon-domain.png)

The subdirectory for the website files will automatically be created

![](images/subdirectory.png)

## Step 2 : Import site files

### 2.1 — Static site

Upload site files to the new subdirectory `public_html/newdomain.com/`

### 2.2 — Wordpress site

#### New WordPress site

[Direct deploy with DesktopServer](#)

#### Migrating existing site

If you are moving an existing see [Migrating Your WordPress site to a new web host](migrate-wordpress-install.md)

## Step 3 : Point domain to your webhost's server

Log into your host's cPanel (ex: siteground) and find the name servers. Example:

`ns1.siteground340.com`
`ns2.siteground340.com`

Log into your domain registrar (ex: namecheap) and find the manage domain / nameservers section. Add the new DNS information.
