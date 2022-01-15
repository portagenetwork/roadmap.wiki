*This section is under editing*

## Docker Installation (Recommended)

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
    * Create a database called **roadmap**
    * Create a user called **roadmap_user** using a temporary password **roadmap_password**
    * Give the privilage for **roadmap** and **test_db** databases to this user

2) Fork the repository and then clone it onto your server
    ```bash
    git clone https://github.com/portagenetwork/roadmap.git
    cd roadmap
    ```

3) Make copies of the YAML configuration files and copy the gem initializer files:
    ```bash
    bin/setup
    ```
    You will see dependencies being installed, sample files being created and corresponding databases being created. Lastly, the Rails server is restarted:

    ![Restart Server](bin_setup.png "Finish bin/setup")

4) We are using **encrypted secrets** instead of encrypted credentials to handle sensitive information. 
    - To add your secrets, run following in your terminal:
    ```bash
    # Example: EDITOR="code --wait" bin/rails secrets:edit
    EDITOR="Your_Favorite_Editor --wait" bin/rails secrets:edit
    ```
    - Your text editor will open an unencrypted version of your secrets. You will need to copy the text bellow with your correct info and save:
    ```bash
        # Used as the base secret for all MessageVerifiers in Rails, including the one protecting cookies.
        secret_key_base: "replace_with_your_secret_key"
        # used in config/initializers/devise.rb
        devise_pepper: "replace_with_your_pepper"
        #used in config/initializers/dragonfly.rb
        dragonfly_secret: "replace_with_your_dregaonfly_secret"
        # used in recaptcha.rb
        recaptcha:
        site_key: 'replace_this_with_your_public_key'
        secret_key: 'replace_this_with_your_private_key'
    ```

> Following sections are under construction

* Run bundler and load the latest DB schema
    ```bash
    gem install bundler  # (if bundler is not yet installed)

    bundle install

    rake db:schema:load

    rake db:seed  # (Unless you are migrating data from an old DMPonline system)
    ```
    _If you are migrating from a legacy DMPonline system follow [this guide instead](https://github.com/DMPRoadmap/roadmap/wiki/Upgrading-from-DMPonline_v4)._

* Install npm (node package manager) and Webpack and then bundle the assets (requires the [installation of node.js](https://nodejs.org/en/download/)). To install node dependencies, run the Webpacker rake task:
    ``` bash
    rake yarn_install
    ```

* Once webpack is running, open a second window/tab and start the application
    ```bash
    rails server
    ```

* Verify that the site is running properly by going to http://localhost:3000 .

* Login as the default administrator: '`super_admin@example.com`' - '`password123`'.

## Important environment variables

We are currently using secrets to handle sensitive information instead of the encrypted credentials.

| Name | Description | Required |
| ---- | ----------- | -------- |
| `ADRL_BINARY_ROOT` | Directory root for local ingest files (defaults to `/opt/ingest` | No |
| `ADRL_DERIVATIVES` | Directory for ADRL to store IIIF derivatives (defaults to `#{Rails.root}/tmp/derivatives`) | No |
| `ADRL_EMAIL` | Email address used as sender for form emails | No |
| `ADRL_MINTER_STATE` | Path to minter statefile (defaults to `#{Rails.root}/tmp/minter-state` | No |
| `ADRL_RIIIF_CACHE` | Directory where RIIIF stores temporary files during derivative creation (defaults to `#{Rails.root}/tmp/network_files`) | No |
| `ADRL_UPLOADS` | Directory where ADRL stores temporary files during upload to Fedora (defaults to `#{Rails.root}/tmp/uploads`) | No |
| `BRANCH_NAME` | Branch name or revision for Capistrano to deploy (defaults to `master`) | No |
| `DATABASE_ADAPTER`| The Rails database adapter to use (defaults to `postgresql`) | Noy |
| `EXPLAIN_PARTIALS` | Debugging variable; when true, prints view information in rendered source | No |
| `FEDORA_BASE` | The base path for Fedora data. | No |
| `FEDORA_PORT` | The port number for the Fedora server (defaults to `8984`) | No |
| `FEDORA_HOST` | The hostname for the Fedora server (defaults to `localhost`) | No |
| `FFMPEG_PATH` | Path to ffmpeg binary (defaults to `ffmpeg`) | No |
| `POSTGRES_DB` | The name of database to use for Rails (defaults to `alexandria`) | No |
| `POSTGRES_HOST` | The hostname for the postgresql server | Yes |
| `POSTGRES_PASSWORD` | The database password | Yes |
| `POSTGRES_PORT` | The port number for the postgresql server | Yes |
| `POSTGRES_USER` | The database user | Yes |
| `RAILS_DB_POOL_SIZE` | The number of connections to use in the Rails database pool | No |
| `RAILS_DB_TIMEOUT` | Timeout threshold for database connections | No |
| `RAILS_QUEUE` | How Rails should queue background jobs (e.g., `inline`, `async`, `resque`; defaults to Resque) | No |
| `RAILS_SERVE_STATIC_FILES` | Whether the Rails server should handle requests to `public` (should be true when not behind a reverse proxy) | No |
| `REDIS_HOST` | The hostname for the redis server (defaults to `localhost`) | No |
| `REDIS_PORT` | The port number for the redis server (defaults to `6379`) | No |
| `SECRET_KEY_BASE` | Secret key base for the application | Yes |
| `SERVER` | Server targeted by Capistrano deployment | Yes, during deploy |
| `SOLR_CORE` | The name of the solr core to use (defaults to `alexandria`) | No |
| `SOLR_HOST` | The hostname for the solr server (defaults to `localhost`) | No |
| `SOLR_PORT` | The port number for the solr server (defaults to `6379`) | No |

## Post Installation
You should perform the following tasks prior to deploying the system on a server that is accessible to the web:

* Delete the users included in the `seeds.rb` file (e.g. `super_admin@example.com`) or at least change their passwords.

* Make sure you change `Rails.application.routes.default_url_options[:host] = "example.org"` (line 100) at `config/environments/production.rb

* Make sure you have created credentials file for your `config/credentials.yml.enc` file (see instructions above).

* Update the site's [Branding](https://github.com/DMPRoadmap/roadmap/wiki/branding).


* Designate/create a default template. If a user creates a plan and specifies no research organization and no funder (or a combination that results in no published templates) then their plan is created using a default template. You must define your default template in the DB by setting `templates.is_default` equal to true.