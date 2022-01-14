The following are a series of common issues people have encountered. Please let us know if you find solutions to other issues that may be useful to the community.

---
**Installation**
1. [pg Installation Error](#1-pg-installation-error) 
2. [Cannot Edit Secret](#1-pg-installation-error) 

**Post Installation**

---

### 1. pg Installation Error

If you find `pg` gem cannot be installed after running `bin/setup` or `bundle install` command, make sure you have **PosgreSQL** and/or its binary package installed on your machine.

For example, in Ubuntu 20, you need to run `sudo apt-get install postgresql libpq-dev` first. 

### 2. 

Running `EDITOR="Your_Favorite_Editor --wait" bin/rails secrets:edit` could just resulting in some message in terminal without opening your favorite editor.

This could happens if you don't set up your editor correctly on your machine. Try `Your_Favorite_Editor` such as `code` in terminal to verify your editor could be open smoothly.

