## Picking up where we left off
* Start with [this code](https://github.com/bucksphp/bucksphp/archive/week6-start.zip)

## This week
All the important stuff we haven't covered yet. Notably, security best practices and third-party libraries.

## Debugging
* [xdebug](http://www.xdebug.org/)
  - [Download link](http://www.xdebug.org/files/php_xdebug-2.3.3-5.6-vc11.dll)

## PHP Security
* SQL injection recap
  - [escape_string](https://secure.php.net/manual/en/mysqli.real-escape-string.php)
  - [prepared statements](https://secure.php.net/manual/en/mysqli.quickstart.prepared-statements.php)
* [Cross-site scripting (XSS)](https://en.wikipedia.org/wiki/Cross-site_scripting)
  - `htmlspecialchars($string, ENT_QUOTES, 'UTF-8')`
* Don't store credentials in version control
  - [Why it's a bad idea](http://www.devfactor.net/2014/12/30/2375-amazon-mistake/)
  - [Twelve-factor app](http://12factor.net/config)
  - [SetEnv](https://httpd.apache.org/docs/2.2/mod/mod_env.html)
    - [example](https://github.com/kenmickles/olpl/blob/master/.htaccess)
  - [dotenv](https://github.com/vlucas/phpdotenv)
  - Create config.php
* How to safely store passwords
  - [Password Hashing](https://secure.php.net/manual/en/faq.passwords.php)
  - [Password Compat](https://github.com/ircmaxell/password_compat)
* Create simple login page

## JSON
* [json_encode](https://secure.php.net/json_encode)
* Create simple AJAX form with jQuery

## Using Third-Party Libraries
* Simple includes
* [Composer](https://getcomposer.org/)
  - [USB-compatible installation](https://getcomposer.org/doc/00-intro.md#manual-installation)
  - [Packagist](https://packagist.org/)
  - [geocoder](http://geocoder-php.org/Geocoder/)
  - [dotenv](https://github.com/vlucas/phpdotenv)

## PHP Frameworks
* [Wordpress](https://wordpress.org/)
  - [Plugins](https://premium.wpmudev.org/blog/wordpress-plugin-development-guide/)
* [MVC (Model-view-controller)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
  - [Example apps](https://github.com/Grafikart/BlogMVC)
* [ORM (Object-relational mapping)](https://en.wikipedia.org/wiki/Object-relational_mapping)
  - [Propel](http://propelorm.org/)
* [List of frameworks](https://github.com/ziadoz/awesome-php#frameworks)
* [Laravel](http://laravel.com/)
* [Slim](http://www.slimframework.com/)

## Requests
* How to upload multiple files at once

## Similar Languages
* [Ruby](https://www.ruby-lang.org/en/)
  - [Rails](http://rubyonrails.org/)
* [Python](https://www.python.org/)
  - [Django](https://www.djangoproject.com/)
* [JavaScript](https://nodejs.org/en/)
  - [Express](http://expressjs.com/)

## Further Reading
* [PHP Security Cheat Sheet](https://www.owasp.org/index.php/PHP_Security_Cheat_Sheet)
* [Awesome PHP](https://github.com/ziadoz/awesome-php) - *"A curated list of amazingly awesome PHP libraries, resources and shiny things."*
* Related Chapters in the Book: 14, 15, 21