## Table of Contents

- [Docker Installation (Recommended)](#docker-installation--recommended-)
- [Local Installation](#local-installation)
  * [Prepare](#prepare)
  * [Installation](#installation)
  * [Important environment variables](#important-environment-variables)
- [Post Installation](#post-installation)

## Docker Installation (Recommended)

> This section is under editing. Please refer to the Local Installation section for now

We provide <a href="https://hub.docker.com/repository/docker/ualbertalib/dmp_roadmap">Docker</a> development environment to simplify your journey of the DMP Assistant. We suggest you to use the most up-to-date Docker platform for a better development experience.

1) Get the latest version of DMP Assistant from **integration** branch:

    ```bash
    # git init  [for an empty folder]
    git remote add upstream https://github.com/portagenetwork/roadmap.git
    git fetch
    git checkout integration
    git pull upstream integration
    git push origin integration
    git checkout -b [my-branch]
    ```

2) Run `docker-compose -f docker-compose-development.yml up --build` command in terminal to set up **database volume**:
    ![Docker Setup Database](DB_Docker.png "Use Docker for Database Setup")

3) DMP Assistant will be available on http://localhost:3000.

4) You can get a Rails console within the docker environment with `docker-compose run web bundle exec rails c`.


## Local Installation

### Prepare

DMP Assistant is a **Ruby on Rails** application that requires the following: 
* **Ruby** `~2.6.x`
* **Rails** `~5`
* **Bundler** `~2.2.x`
* **MySQL** `>=5`
* **PostgreSQL** `>=9.2`
* **Yarn** `~1.22.x`
* **Node.js** `~12.x` for management of assets
* **ImageMagick** used by the Dragonfly gem to manage logos
* **Optional** : we suggestion you to use ruby AND/OR node package management application, such as <a href="https://rvm.io">rvm</a> and <a href="https://github.com/nvm-sh/nvm">nvm</a>, for a better development environment control

You can find more details on how to install Ruby on Rails applications are available from the Ruby on Rails site. 

Refer the following documentations for installing the MySQL database server and creating your first user and database. Be sure to follow the instructions for your particular environment.
* MySQL documentation:
  * Install: http://dev.mysql.com/downloads/mysql/
  * Create a user: http://dev.mysql.com/doc/refman/8.0/en/create-user.html
  * Create the database: http://dev.mysql.com/doc/refman/8.0/en/creating-database.html

You may also find the following resources useful:
* The Getting Started Guide: http://guides.rubyonrails.org/getting_started.html
* Ruby on Rails Tutorial Book: http://www.railstutorial.org/

### Installation

1) Create your database 
    * For MySQL: Select UTF-8 Unicode (`utf8mb4`) encoding.
    * Create a new user called **roadmap_user** using a temporary password **roadmap_password**
    * Give the privilege for **roadmap** and **test_db** databases to this user (these databases will be created in step3 ) 

2) Fork the repository and then clone it onto your server
    ```bash
    git clone https://github.com/portagenetwork/roadmap.git
    cd roadmap
    ```

3) Make copies of the YAML configuration files and copy the gem initializer files:
    ```bash
    # You will need clean and empty database for this setup
    # BACKUP your old database first if you need

    bin/setup
    ```
    You will see dependencies being installed, sample files being created and corresponding databases being created. Lastly, the Rails server is restarted:

    ![Restart Server](bin_setup.png "Finish bin/setup")

4) We are using **secrets** instead of encrypted credentials to handle sensitive information now. 
    - Check `.env` file to change the environment variables you need to set up externally and locally. See [Important Environment Variables](#important-environment-variables) for explanations of variables.   
    - Refer the `config/secret.yml` file defines the deployment environments that variables apply for.
    - An example of **minimized** `.env` file could looks like:
    ![Sample Env File](Sample_Env.png "Sample Env File")

6) Make sure you have **npm** (node package manager) installed, Then install the node dependencies by running the Webpacker rake task:
    ``` bash
    rake yarn:install
    ```

7) Once webpack is running, open a second window/tab and start the application
    ```bash
    rails server
    ```

8) Verify that the site is running properly by going to http://localhost:3000 using any of the four tested accounts that is load in `seeds.rb`:
    | Email | Password |
    | ---- | ----------- |
    | super_admin@example.com | password123 |
    | funder_admin@example.com | password123 |
    | org_admin@example.com | password123 |
    | org_user@example.com | password123 |

![Log In](Log_In.png "Log In UI")

9) You should log in successful and see your dashboard:

    ![Finish Installation](Finish_Installation.png "Finish Installation")

    Congratulations for finishing your installation! Now start your journey with DMP Assistant!

### Important environment variables

You can find the `.env` file at the root of the project folder. Change following environmental variables based on your need:

| Name | Description | Default Value |
| ---- | ----------- | -------- |
| `RECAPTCHA_SECRET_KEY` | api key for reCAPTCHA | |
| `RECAPTCHA_SITE_KEY` | api key for reCAPTCHA | 
| `SECRET_KEY` | for encrypting the contents of cookie-based sessions | |
| `SECRET_KEY_BASE` | for encrypting the contents of cookie-based sessions |  |
| `DEVISE_SECRET_KEY`| for password encrypting | |
| `DEVISE_PEPPER`| for password encrypting |  |
| `RAILS_ENV`| for rails environment setup |`development`|
| `MYSQL_DATABASE`| MySQL database name | `roadmap` |
| `MYSQL_USER`| MySQL database user | `roadmap_user` |
| `MYSQL_PASSWORD`| MySQL database password | `roadmap_password` |
| `MYSQL_ROOT_PASSWORD`| MySQL database root password | `secret_password` |
| `DRAGONFLY_SECRET` | for store data | |
| `TRANSLATION_IO_API_KEY`| OPTIONAL. Change this if you want to sync with translation.io. Contact support@portagenetwork.ca for detail  | |
| `WICKED_PDF_PATH` | OPTIONAL. wkhtmltopdf needs to be installed for PDF generation/download. See https://wkhtmltopdf.org for download and setup process | `/usr/local/bin/wkhtmltopdf` |

## Post Installation

You should perform the following tasks prior to deploying the system on a server that is accessible to the web:

1. Delete the users included in the `seeds.rb` file (e.g. `super_admin@example.com`) or at least change their passwords. You can also do a **data dump** if you have a SQL file ready.

2. Update the site's [Branding](https://github.com/DMPRoadmap/roadmap/wiki/branding).

3. Designate/create a default template. If a user creates a plan and specifies no research organization and no funder (or a combination that results in no published templates) then their plan is created using a default template. You must define your default template in the DB by setting `templates.is_default` equal to true.