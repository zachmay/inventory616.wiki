# Welcome

Welcome to the inventory616 wiki!

# Introduction

In this project, we will be implementing the proposed inventory app.

Broadly, one group will implement a [RESTful API](http://en.wikipedia.org/wiki/Representational_state_transfer) that will implement the basic operations of the inventory system: creating and editing facility records and inventory information, recording check-ins, etc. Another group will be responsible for developing a web-based front end that will use the API to talk to the server. 

The back end will be implemented using the PHP language. In particular, we will use the [Laravel framework](http://laravel.com/) which is a widely-used PHP implementation of the [Model-View-Controller pattern](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) for web apps. We will use MySQL for the database, although Laravel's ORM [Eloquent](http://laravel.com/docs/5.0/eloquent) should keep us from needing to write much SQL by hand.

The front end will use pure HTML 5 (using Laravel's [Blade templating engine](http://laravel.com/docs/5.0/templates)) and JavaScript. Our inventory app is suitable to be created as a [single-page app](http://en.wikipedia.org/wiki/Single-page_application), however the JavaScript frameworks ([AngularJS](https://angularjs.org/), [Ember](http://emberjs.com/), [Backbone.js](http://backbonejs.org/), [ReactJS](http://facebook.github.io/react/), etc.)  to implement these can have quite a learning curve. We will need to discuss our approach based on the comfort level individual group members have with JavaScript. Since we don't have dedicated designers, we will use [Bootstrap](http://getbootstrap.com/) to make things presentable.

# Set Up

Because of the semester's time constraints, we need to get all members of the group up and ready to write code as quickly as possible. We also need to be sure that code submitted by one group works when loaded up on another machine. We will use virtual machines to make this happen.

On each of your machines, you will need to install the following

- [VirtualBox](https://www.virtualbox.org/): free virtualization software to run the VM,
- [Vagrant](https://www.vagrantup.com/): software for managing virtual environments.

A third piece of software, [Ansible](http://www.ansible.com/home), which you will not need to install yourself, will automatically configure our VM once it's running. It's pretty cool! 

Then, follow these instructions. These should work from the command line on either Linux or Mac OS X. I don't have a Windows box to test on.

- Make sure your GitHub SSH keys are created. Follow [these instructions](https://help.github.com/articles/generating-ssh-keys/)

- Clone this repo: `git clone git@github.com:zachmay/inventory616.git`. This creates an directory `inventory616`. Go to that directory.

    - You should see a file `Vagrantfile` and a directory `ansible`. `Vagrantfile` is essentially a description of the VM image we want to set up and `ansible` contains the Ansible instructions for how to set up the software and configuration of that image once it is ready.

- Run `vagrant up`. Vagrant will go out and download an image of Ubuntu Linux (14.04, Trusty Tahr), initialize the VM, and install the OS from that image onto the VM. Then, it will invoke Ansible on the VM to finish configuring everything (this is called "provisioning"). It may ask for your local password: this is to give Virtualbox the permissions to mount the current directory as a network share on the VM. This step may take a while.

- Once all that is done, you should have a running web server. In particular:
    - The directory you're currently in on the host machine will be mounted as `/web` on the VM. This is convenient, because that's exactly where the project's source code needs to be.
    - You can access the VM at `192.168.33.99`, but you may want to add an entry for `vagrant.dev` pointing to that IP address in your hosts file.
    - If you want to SSH to the VM, you can just run `vagrant ssh` (from the project directory on the host machine, of course).
    - If you want to shut down the VM, run `vagrant halt`.
    - If you have messed up the VM in any way, just start fresh: `vagrant destroy` then `vagrant up`.
    - If anything in the server set up changes (e.g., you see an updated file in `ansible/` when you pull in changes from GitHub), you can run `vagrant provision` (or `vagrant up --provision` if your VM isn't currently running) to re-provision the VM.

- Our PHP code has other dependencies. `vagrant ssh` to log into the VM, change to the `/web` directory and run `composer install` to grab these.
    -  PHP dependencies (including libraries and frameworks and *their* dependencies) are managed with a tool called Composer, which Ansible has already installed on our server for us.
    - The file `composer.json` determines which packages our app depends on we can specify a range of versions our app is willing to work with. For that reason, Composer will look for a file `composer.lock` for information on specific versions to install. If `composer.lock` doesn't exist, it creates it. Both `composer.json` and `composer.lock` are tracked in version control.

- Now you will need to set up the database. Laravel offers a framework for specifying database migrations in PHP code. To perform the migration, from `/web` on the VM, run `php artisan migrate`.
    - Migrations allow us to keep revisions to the database structure in the same source repository as the code that depends on that database structure.
    - Database migration files live in `database/migrations/` within the project directory. Existing migrations should not be edited once they have been committed. Instead, if you need to alter a table or column, write a new migration to make the needed change.
    - `artisan` is a Laravel's command-line tool for performing common tasks like running migrations or creating barebones files to fill in.

- You can also populate your database with some basic information by running `php artisan db:seed`. 
    - This will wipe everything that's currently in the database, so be careful.
    - If you want to write a test, consider adding relevant records to the seed script in `database/seeds`.

    