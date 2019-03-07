## Prerequisites to any build
1. Bring along a PostgreSQL DB (I am using v11, managed offering from DigitalOcean).
2. Set your environment variable as below
3. For preparing the database execute `dbsetup.py`

## How to build with Docker
You can clone the repo and use a `docker build .` with the packaged Docker build file. You just need to include environment variable in the build for the PostgreSQL and the Twilio details (before the CMD)

`ENV FS_DB="postgres://username:password@database-host:5432/dbname?sslmode=require"`

`ENV twilio_account_SID=token`

`ENV twilio_auth_token=token`

`docker build --tag facility-rating .`

`docker run -t -d --name facility-rating -p 8080:8080 facility-rating`

## How to run Python native
In your python env just run `app.py` ensuring you have environment variable exported FS_DB

`export FS_DB="postgres://username:password@database-host:5432/dbname?sslmode=require"`

Details in the k8s section on publishing this to Azure Container Registry

## Hosting in Kubernetes
I am hosting in Kubernetes. Setup k8s with your image repository in secrets. See [my post](https://blog.gspncr.com/using-azure-container-registry-in-kubernetes/) on using Azure Container Registry with Kubernetes.

## CICD Pipeline
I am using CodeFresh CICD which integrates nicely from Github -> Azure Container Registry (CodeFresh can also host your docker image for free) -> Azure Kubernetes Service