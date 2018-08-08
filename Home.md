# How to test

## With built-in SwaggerUI

0. Make sure you have abstained the `keyfile.json` (in the email) and put it under `$PROJECT_DIR/scripts`. Make sure you have not changed the file name `service-keyfile.json`.
1. Launch the application with the given `launch.sh` script
1. Access `http://localhost:8080/swagger` with your favorite web browser

Swagger UI is primarily used for development. In order to test properly, use [Postman](https://www.getpostman.com/products) or [Insomnia](https://insomnia.rest) or a RESTful client.

## Using PostMan

1. Import `api-docs` from the running web server `http://localhost:8080/swagger/api-docs`
2. By default, the scheme is `https`. If that is the case, update to `http` and begin testing

## Note
- ALL APIs except for login requires `Authorization` header
- Access tokens expires in 1h