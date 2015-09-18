## Creating a Dynamic Website with PHP & MySQL
> You will learn all of the steps to build a product website for a business, using open-source tools that are robust, reliable and free. You will learn how to set up a database, build forms to maintain contents, and build interactive pages that make it easy for your customers to find your products. The code and techniques used here are equally useful for companies with many products, as well as artisans, craftspeople, small retailers, and others with just a few products. They can also be used to create dynamic websites allowing user logins, personalization, processing of forms and email, and much more. Bring a 2 Gig flash drive to class.
>
> **Prerequisite:** The HTML/JavaScript courses OR a general understanding of programming is suggested. Course # WITAC 3000, Text: Beginning PHP and MySQL: From Novice to Professional, Fourth Edition by W. Jason Gilmore, ISBN # 978-1-4302-3114-1.

Get ahead of the game (and be able to load this page on your computer) by creating an account on GitHub.com.

## Who am I?
* My name is [Ken Mickles](http://kenmickles.com).
* I taught this class a couple times in 2007 and 2012.
* I'm a partner at a small consulting company called [Fancy Rabbit Software Co.](http://fancyrabbit.co).
* Before that, I worked for [TripAdvisor](http://tripadvisor.com) and [Where I've Been](http://whereivebeen.com).
* I'm on [LinkedIn](http://linkedin.com/in/kenmickles) and [GitHub](http://github.com/kenmickles).
  
## Who are you?
* What's your name?
* What do you do?
* What do you hope to accomplish by taking this course?
   
## Class Overview
* The primary goal is for **you** to *understand* how a modern dynamic website is put together.
* I'm here to help you build the thing you said you wanted to build.
* In class, we're going to code a web store together.
* Weekly class structure
 * 2-3 hours of working on the class project (web store)
 * 30 minute lunch break
 * Lab time / individual projects / Q&A til we get bored

## Anatomy of a Dynamic Website
![A diagram](http://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Scheme_dynamic_page_en.svg/1000px-Scheme_dynamic_page_en.svg.png)

### Website = [HTML5](http://en.wikipedia.org/wiki/HTML5) + [CSS](http://en.wikipedia.org/wiki/CSS) + [JavaScript](http://en.wikipedia.org/wiki/JavaScript) + [Server-side scripting language](http://en.wikipedia.org/wiki/Server-side_scripting) + [Database](http://en.wikipedia.org/wiki/DBMS)
 
**Client-side / Front-end (the parts that run on the user's computer)**
* [HTML5](http://en.wikipedia.org/wiki/HTML5) (HyperText Markup Language) is a markup language. It describes what will appear on the page, and how important each element will be.
* [CSS](http://en.wikipedia.org/wiki/CSS) (Cascading Style Sheets) is a stylesheet language used to describe the presentation of a document written in a markup language. It defines how the site will look.
* [JavaScript](http://en.wikipedia.org/wiki/JavaScript) is a (usually) client side scripting language. It runs on the computer of the user connecting to your website and is most often used to provide user-interface niceties.
 
*Server-side / Back-end (the parts that run on your web server)*
* [PHP](http://en.wikipedia.org/wiki/PHP) is a server-side scripting language, as are [Ruby](http://en.wikipedia.org/wiki/Ruby_(programming_language)), [Python](http://en.wikipedia.org/wiki/Python_(programming_language)), [Java](http://en.wikipedia.org/wiki/Java_(programming_language)), [Perl](http://en.wikipedia.org/wiki/Perl), [ASP.NET](http://en.wikipedia.org/wiki/ASP.NET), [ColdFusion](http://en.wikipedia.org/wiki/ColdFusion), and (sometimes) [Javascript](http://en.wikipedia.org/wiki/nodejs). Server-side scripts determine what will be presented to a user by running code on the web server to generate dynamic HTML pages.
* [MySQL](http://en.wikipedia.org/wiki/MySQL), [Microsoft SQL Server](http://en.wikipedia.org/wiki/Microsoft_SQL_Server), [Oracle](http://en.wikipedia.org/wiki/Oracle), [PostgreSQL](http://en.wikipedia.org/wiki/PostgreSQL), [SQLite](http://en.wikipedia.org/wiki/SQLite), etc. are relational database management systems ([RDBMS](http://en.wikipedia.org/wiki/RDBMS)). RDBMSs hold the actual content or data of the website (page text, news articles, usernames, etc). This information can be accessed from a server-side scripting language by using [SQL](http://en.wikipedia.org/wiki/SQL) (structured query language) statements. SQL is used to create, retrieve, update and delete data from database management systems. It is very concise and relatively easy to learn.
  * These days a lot of folks are also using non-relational database management systems ([NoSQL](http://en.wikipedia.org/wiki/NoSQL)) like [MongoDB](http://en.wikipedia.org/wiki/MongoDB), [CouchDB](http://en.wikipedia.org/wiki/CouchDB), and [Cassandra](http://en.wikipedia.org/wiki/Cassandra), but we don't care about those right now.
 
## The Parts We Care About
* PHP
* MySQL
* HTML5/CSS/JavaScript (a little)

## What is PHP?
* [History](https://en.wikipedia.org/wiki/PHP)
* Where does it fit in (vs. Ruby, JavaScript, Python, etc.)?
* Who uses it in 2015?

## OK. Let's Install Some Tools
* [XAMPP Portable](http://portableapps.com/apps/development/xampp) - [Download](http://bucksphp.com/assets/xampp-win32-5.6.12-0-VC11-installer.exe)
* [Sublime Text 3 Portable](http://www.sublimetext.com/3) - [Download](http://bucksphp.com/assets/Sublime%20Text%20Build%203083.zip)

```php
<?php echo 'hello, world!'; ?>
```

## PHP Basics
* Variables
  - string
  - integer
  - float
  - boolean
* Control flow: if/else
* Control flow: switch
* Arrays
* Loops: for and foreach
* Loops: while and do-while
* Functions

## Web Hosting
* [Shared](http://en.wikipedia.org/wiki/Shared_web_hosting_service)
* [VPS](http://en.wikipedia.org/wiki/Virtual_private_server)
* [Cloud](http://en.wikipedia.org/wiki/Cloud_computing)
* [Co-location](http://en.wikipedia.org/wiki/Colocation_centre) / [Dedicated](http://en.wikipedia.org/wiki/Dedicated_hosting_service)
* [Recommended Hosting Providers](https://github.com/bucksphp/bucksphp/wiki/Recommended-Hosting-Providers)

## Version Control
* [Git](https://en.wikipedia.org/wiki/Git_\(software\)) (vs. CVS, SVN, etc.)
* GitHub (as resume)
* Create GitHub account
* Install software

***

## Bonus Topics
* Mac install
 * [Easy install with MAMP](http://www.mamp.info/en/index.html)
 * [More difficult install with Homebrew](https://guynathan.com/install-lamp-stack-on-mavericks-with-homebrew-with-php-mcrypt)
* [Recommended Software](https://github.com/bucksphp/bucksphp/wiki/Recommended-Software)

## Related Chapters in the Book
* 1-5

## This week's code
* https://github.com/bucksphp/bucksphp/releases/tag/week1

## Lab Time
* Pick your project
  - website for your business
  - ecommerce site
  - social network for cats
  - API for mobile app
  - blog
* And/or, [do this](https://www.codecademy.com/tracks/php)
* Q&A