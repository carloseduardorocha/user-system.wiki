To install the project on your development machine, follow these steps:

## 📌 Pre-requisites

Make sure you have <a href="https://docs.docker.com/get-docker/" target="_blank">Docker</a> and <a href="https://docs.docker.com/compose/install/#install-compose" target="_blank">Docker Compose</a> installed on your machine.

## 📌 Project Setup and Dependencies

### 1 - Clone the project repository

Run the following command in your terminal to clone the project:

```bash
# Clone the repository via SSH
git clone git@github.com:carloseduardorocha/user-system.git
```

### 2 - Set up the environment

Navigate to the project directory by running the following command:

```bash
cd user-system/
```

Duplicate the `.env.example` file and rename the copy to `.env`:

```bash
cp .env.example .env
```

### 3 - Install the composer:
```ssh
composer install
```

### 4 - Start the Docker development container

Start the container by running the following command:

```bash
./vendor/bin/sail up -d
```

### 5 - Run migrations, generate the application key, generate the JWT secret and setup Laravel Passport

Inside the project folder, run the following steps:

#### 5.1 - Run migrations and seed the database

```bash
./vendor/bin/sail artisan migrate:fresh --seed
```

#### 5.2 - Generate the application key

```bash
./vendor/bin/sail artisan key:generate
```

#### 5.3 - Generate JWT Secret key

```ssh
./vendor/bin/sail artisan jwt:secret
```

#### 5.4 - Setup Laravel Passport

```ssh
./vendor/bin/sail artisan passport:client --client
```

Answer the requested questions in the terminal to finish the configuration. <br/>
_Suggested Answers:_

```txt
What should we name the client?
> General
``` 
🚨 **Warning:** Save the generated client id and secret to use on API Auth Request: `/oauth/token`

#### 5.5 - Deploying Laravel Passport Keys

```ssh
./vendor/bin/sail artisan passport:keys --force
```

### 6 - Set up the local environment

#### 6.1 - Add a local domain for the application

Add the following line to your system’s `hosts` file to point the domain to your local machine:

```bash
sudo nano /etc/hosts
```

Then add this line at the file:

```bash
# user-system
127.0.0.1 user-system.local
```

## ⚡ Ready!

Your application should now be running under the following domain:
<a href="http://user-system.local:92" target="_blank">http://user-system.local:92</a>


***

## 💡 Tips

### 1 - Database Information

If you want to configure access to an DBMS (Database Management System) - like MySQL Worckbench - for the project, the default values are as follows:

```bash
DB_HOST=127.0.0.1
DB_PORT=3322
DB_DATABASE=user_system
DB_USERNAME=sail
DB_PASSWORD=password
```

### 2 - Running Quality Assurance (QA) Checks

To run all quality assurance checks, use the following command:

```bash
./vendor/bin/sail composer qa
```

This command executes the following tools:

* **Laravel Pint** – Automatically formats your PHP code according to the PSR-12 coding standard.
```bash
./vendor/bin/pint -v
```
* **PHPUnit** – Runs the test suite to ensure application stability.
```bash
./vendor/bin/sail artisan test
```
* **PHPStan** – Performs static code analysis to detect potential issues in the codebase.
```bash
./vendor/bin/phpstan analyse -c phpstan.neon --memory-limit 512M
```
By running `sail composer qa`, you ensure that your code is properly formatted, tested, and analyzed for potential issues.

***

## Got any questions? Watch the tutorial video!
* If you have any doubts during the installation process, check out our tutorial video for a detailed step-by-step guide. [Watch the tutorial video here](https://www.loom.com/share/f6aac788143e4333af7dbaf73c9c90b5?sid=b8621f6e-947c-4680-b440-adda2bb71cdf)