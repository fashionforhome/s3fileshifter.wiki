# Deployment

### Requirements:
[Composer](https://getcomposer.org/)

### Build the tool:
To build the tool you have to run:

`composer install`

### Configure the tool:
To configure the tool you need to place a config.json under /resources in the projects directory. In this config file you have to fill in your s3 credentials.

**Attention** the "version" and "region" fields are mandatory, they are relevant for the s3 API