The following are a series of common issues people have encountered. Please let us know if you find solutions to other issues that may be useful to the community.

---
**Installation**
1. [pg Installation Error](#1-pg-installation-error) 
2. [Cannot Edit Secret](#1-pg-installation-error) 

**Post Installation**

1. [The page isn’t redirecting properly Error](#1-the-page-isnt-redirecting-properly-error)

2. [Cannot Interpret SASS file](#2-cannot-interpret-sass-file)
3. [Webpacker can't find application.js](#3-webpacker-cant-find-application-js)
---

## Installation

### 1. pg Installation Error

If you find `pg` gem cannot be installed after running `bin/setup` or `bundle install` command, make sure you have **PosgreSQL** and/or its binary package installed on your machine.

For example, in Ubuntu 20, you need to run `sudo apt-get install postgresql libpq-dev` first. 

### 2. Cannot Edit Secret

Running `EDITOR="Your_Favorite_Editor --wait" bin/rails secrets:edit` could just resulting in some message in terminal without opening your favorite editor.

This could happens if you don't set up your editor correctly on your machine. Try `Your_Favorite_Editor` such as `code` in terminal to verify your editor could be open smoothly.

## Post Installation

### 1. The page isn’t redirecting properly Error

After you finish the installation process and open the `localhost:3000` for the first time, you might see a `The page isn’t redirecting properly Error` error message in your browser. This could be a reminder that your `RECAPTCHA_SITE_KEY` and `RECAPTCHA_SECRET_KEY` environment variables is not set properly.

Check your `.env` file for the `RECAPTCHA_SITE_KEY` and `RECAPTCHA_SECRET_KEY` variables. After assigning the correct value, restart your server to solve this problem.

### 2. Cannot Interpret SASS file

If you see following after opening the `localhost:3000` for the first time:
```bash
import not found or unreadable: ../../../node_modules/bootstrap-sass/assets/stylesheets/_bootstrap.scss
```
You might use the wrong version of `node`. Check to make sure version of node is **12**, then run `npm install yarn` and `rake yarn:install` again.

### 3. Webpacker can't find application.js

If you see following after opening the `localhost:3000` for the first time:
```bash
Webpacker can't find application.jsin /home/pengyin/RoRWorkspace/roadmap/public/packs/manifest.json. Possible causes:
....
```
You might use the wrong version of `node`. Check to make sure version of node is **12**, then run `npm install yarn` and `rake yarn:install` again.