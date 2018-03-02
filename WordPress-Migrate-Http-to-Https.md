## Back Up Website

* backup site files via Cpanel

* backup database via phpmyadmin

## Implement SSL Certificate

* https://certbot.eff.org/

* Cloudflare

## Add HTTPS to the WordPress Admin Area

open `wp-config.php` in your WordPress root folder and add the following lines
```
define('FORCE_SSL_ADMIN', true);
```
```
$_SERVER['HTTPS'] = 'on';
```

## Update the Site Address

![Update the site address](https://websitesetup.org/wp-content/uploads/2017/11/move-your-website-to-https-change-WordPress-settings.jpg)

## Change Links in Your Content and Templates

Now it’s time to update any links in your content and database that include the old HTTP protocol. A plugin like 
[Velvet Blues ](https://wordpress.org/plugins/velvet-blues-update-urls/)
or
[Search and Replace script](https://interconnectit.com/products/search-and-replace-for-wordpress-databases/)
can help with that.

Using the metrix

`http://` to `https://`

`http://www` to `https://`

If you have links to external resources and assets in your theme templates and function files with absolute HTTP links, it’s important to correct these, too. Things to consider:

* Images, videos, audio hosted on your site
* Web fonts
* iframes
* JavaScript and CSS files or assets referenced within those files
* Internal links

If possible, change your links to `//` instead of `https://`. They will then create relative links by themselves!

## Implement 301 Redirects in .htaccess

```
<IfModule mod_rewrite.c>
RewriteEngine On
# http www to https non www
RewriteCond %{HTTPS} off [OR]
RewriteCond %{HTTP_HOST} ^www\. [NC]
RewriteCond %{HTTP_HOST} ^(?:www\.)?(.+)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,NE,R=301]
</IfModule>
```
```
<IfModule mod_rewrite.c>
RewriteEngine On
# http non www to https www
RewriteCond %{HTTP_HOST} !^www\. [NC]
RewriteRule ^(.*)$ http://www.domain.com/$1 [L,R=301]
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://www.domain.com/$1 [L,R=301] 
</IfModule>
```
To fix the redirection loop which applying the wildcast http to https redrection,
replace the code above with the following code.
```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{HTTP:X-Forwarded-Proto} !https
RewriteRule .* https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</IfModule>
```

## Test and Go Live

Ok, now that we are done with the main steps, it’s time to test if everything works correctly. For that, head on over to [SSL Test](https://www.ssllabs.com/ssltest/). Here, input your domain name and click Submit. This will give you an overall score of how well you implemented SSL on your site and details to find out potential issues in order to fix them.

After that, crawl your site with a tool like [SSL Check](https://www.jitbit.com/sslcheck/). That way, you can catch any leftover links that you forgot. If everything fine, it’s time to go live. Well done! Now you only need update some peripheries.

## Update Your Site Environment

**Update your sitemap** — Ideally, your SEO plugin does this automatically. However, it does’t always work that way. With Yoast SEO you might have to switch off an on the plugin once for it to update the sitemap. Don’t forget to include it in your robots.txt file and update all other hardcoded links you might have there.

**Add site to your webmaster tools** — Go to every webmaster tool you are using and add the HTTPS version of your site as a new property. While you are there, upload the new sitemap. You might also consider doing a fetch and crawl and submit any disavow files that are already active for the old version of your site.

**Update your CDN** — If you are using a content delivery network (one of the ways to s), you also need to switch it to SSL. Many of them have that feature built in and your CDN should have documentation on this. Otherwise ask their support to help you.

**Make the switch in your analytics** — If your analytics need a default URL, make sure to upgrade it with the new prefix. For Google Analytics, you find the option under Admin > Property Settings > Default URL. Also, note down when you made the switch to HTTPS to understand traffic changes.

**Preserve social share counts** — If you show social share counters on your site, you might have to make some changes in order to keep them up to date. Check this guide for details. Don’t forget to update the links to your site in your social profiles! And do the same in your email templates.

## Reference

https://websitesetup.org/http-to-https-wordpress/

https://wordpress.stackexchange.com/questions/170165/wordpress-wp-admin-https-redirect-loop

https://stackoverflow.com/questions/18328601/redirect-loop-while-redirecting-all-http-requests-to-https-using-htaccess/