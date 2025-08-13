# Docker WordPress Environment

A simplified yet refined Docker Compose workflow that sets up a LEMP network of containers for local WordPress development.

This project provides a ready-to-use environment with Nginx, PHP-FPM, MySQL, and WP-CLI, all configured to work together seamlessly for developing and testing WordPress sites.

## Requirements

Before you begin, ensure you have the following installed on your system:

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Getting Started

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/docker-compose-wordpress.git
    cd docker-compose-wordpress
    ```

2.  **Start the services:**
    To spin up the containers, run the following command. This will build the necessary images and start the services in detached mode.
    ```sh
    docker-compose up -d --build
    ```

3.  **Set up WordPress:**
    Once the containers are running, you need to install WordPress. You can do this by using the included WP-CLI service.
    ```sh
    docker-compose run --rm wp core download
    ```
    This will download the latest version of WordPress into the `wordpress` directory.

4.  **Access your site:**
    You can now access your WordPress site in your web browser at [http://localhost](http://localhost). You will be guided through the final steps of the WordPress installation, such as creating an admin user.

    When prompted for database credentials, use the following:
    - **Database Name:** `wp`
    - **Username:** `wp`
    - **Password:** `secret`
    - **Database Host:** `mysql`

## Services

This environment consists of four main services defined in the `docker-compose.yml` file:

-   **`site` (Nginx):** The web server that serves your WordPress files.
    -   Exposed ports: `:80` (HTTP) and `:443` (HTTPS).
    -   A self-signed SSL certificate is included for local HTTPS development.
-   **`mysql` (MySQL):** The database server.
    -   Uses the `mysql:5.7` image.
    -   Exposed port: `:3306`.
-   **`php` (PHP-FPM):** The PHP processor.
    -   Uses the `php:7.4-fpm-alpine` image.
    -   Includes the `mysqli`, `pdo`, and `pdo_mysql` extensions.
-   **`wp` (WP-CLI):** A service for running WP-CLI commands.
    -   This allows you to manage your WordPress installation from the command line without installing WP-CLI on your local machine.

## WP-CLI Usage

You can run any WP-CLI command by prefixing it with `docker-compose run --rm wp`. For example:

-   **List users:**
    ```sh
    docker-compose run --rm wp user list
    ```
-   **Install a plugin:**
    ```sh
    docker-compose run --rm wp plugin install woocommerce --activate
    ```

## Persistent MySQL Storage

By default, your MySQL data will be removed when you destroy the Docker containers. To make your data persistent, follow these steps:

1.  Create a `mysql` directory in the project root:
    ```sh
    mkdir mysql
    ```

2.  Uncomment the following lines in the `docker-compose.yml` file under the `mysql` service:
    ```yml
    # volumes:
    #   - ./mysql:/var/lib/mysql
    ```
    to
    ```yml
    volumes:
      - ./mysql:/var/lib/mysql
    ```
This will mount the `mysql` directory on your host to the MySQL container, ensuring your data persists across restarts.
