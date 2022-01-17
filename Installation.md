
## Docker Installation (Recommended)

> This section is under editing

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

2) Run `docker-compose run` command in terminal. DMP Assistant will be available on http://localhost:3000.

3) You can get a Rails console within the docker environment with `docker-compose run web bundle exec rails c`.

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
    * Give the privilege for **roadmap** and **test_db** databases to this user (these databases will be created in step3) 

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

4) We are using **secrets** instead of encrypted credentials to handle sensitive information now. Check `.env` file for the environment variables you need to set up externally and locally. Refer the `config/secret.yml` file defines the environments that variables apply for.

6) Make sure you have **npm** (node package manager) installed, Then install the node dependencies by running the Webpacker rake task:
    ``` bash
    rake yarn:install
    ```

7) Once webpack is running, open a second window/tab and start the application
    ```bash
    rails server
    ```

8) Verify that the site is running properly by going to http://localhost:3000

### Important environment variables

You can find the `.env` file at the root of the project folder. Change following environmental variables based on your need:

| Name | Description | Default Location |
| ---- | ----------- | -------- |
| `SECRET_KEY` |  | `.env` |
| `SECRET_KEY_BASE` |  | `.env` |
| `DEVISE_SECRET_KEY`| | `.env` |
| `DEVISE_PEPPER`| | local |
| `RAILS_ENV`| default=`development` | `.env` |
| `MYSQL_DATABASE`| default=`roadmap`| `.env` |
| `MYSQL_USER`| default = `roadmap_user`| `.env` |
| `MYSQL_PASSWORD`| default=`roadmap_password`| `.env` |
| `MYSQL_ROOT_PASSWORD`| default=`secret_password`| `.env` |
|`DRAGONFLY_AWS`|
|`DRAGONFLY_SECRET`|
| `TRANSLATION_IO_API_KEY`| | `.env` |
| `WICKED_PDF_PATH` | |`.env` |
| `RECAPTCHA_SECRET_KEY` |
| `RECAPTCHA_SITE_KEY` |

## Post Installation
You should perform the following tasks prior to deploying the system on a server that is accessible to the web:

* Delete the users included in the `seeds.rb` file (e.g. `super_admin@example.com`) or at least change their passwords.

* Make sure you change `Rails.application.routes.default_url_options[:host] = "example.org"` (line 100) at `config/environments/production.rb

* Make sure you have created credentials file for your `config/credentials.yml.enc` file (see instructions above).

* Update the site's [Branding](https://github.com/DMPRoadmap/roadmap/wiki/branding).

* Designate/create a default template. If a user creates a plan and specifies no research organization and no funder (or a combination that results in no published templates) then their plan is created using a default template. You must define your default template in the DB by setting `templates.is_default` equal to true.