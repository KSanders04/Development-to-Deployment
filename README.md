# CS495 Deployment Assignment

## 1. Create a PHP Development Environment

1. Create an empty repository with a name similar to this assignment.
2. Open it in Codespaces.
3. Create an `index.php` file with the following content (replace the name with yours):

```php
<?php
    echo "Hello CS495 Deployment by YOUR_NAME!";
?>
```
Run it through the terminal:
```
php -S localhost:8000
```
Open the address in your browser to verify it works.

## 2. Dockerize the Development Environment
Create a file named Dockerfile in the project root with this content:
```dockerfile
FROM php:8.3-apache
COPY index.php /var/www/html/index.php
```
Build the Docker image:
```
docker build -t 495-deploy .
```

Run the container:
```
docker run -d --name php-container -p 8080:80 495-deploy
```
Visit the provided address in your browser to see it running.

## 3. Push to Docker Hub
Create an account at: https://hub.docker.com

Create a repository named 495-deploy.

Log in from Codespaces:
```
docker login
```
If logged in as codespacesdev, log out and log in again:
```
docker logout
```
```
docker login
```
Follow the provided URL and complete authentication.

Tag your image (replace USERNAME):
```
docker tag 495-deploy USERNAME/495-deploy
```
Push the image:
```
docker push USERNAME/495-deploy
```
Confirm the image appears in your Docker Hub repository.

## 4. Deploy to Google Cloud
Go to https://console.cloud.google.com and create an account if needed.

Create a new project.

Ensure a billing account is attached (free credits apply).

Switch to your project.

Search for Cloud Run.

Go to Services → Deploy Container.

Select Deploy one revision from an existing container image.

Enter your image (replace USERNAME):

USERNAME/495-deploy

Use this service name:
```
deploy-495
```
Select Allow Public Access.

Expand Containers, Volumes, Networking, Security and set port:
80
Click Create.

Visit the Cloud Run URL to confirm it matches your local output.
