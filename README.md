Microservices Containerization Using Docker and Docker Compose
1. Objective
Containerize a Node.js microservices application using Docker and
orchestrate the services with Docker Compose.
The project contains four services:
Service             Port Application file

User Service        3000 `app.js`
Product Service     3001 `app.js`
Order Service       3002 `app.js`
Gateway Service     3003 `app.js`
> **Note:** The assignment overview mentions three services, but the
> provided deliverable structure includes `order-service`. This activity
> includes all four services.
2. Project Structure
The `submission` directory should have this structure:
``` text
submission/
├── user-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── product-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── order-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── gateway-service/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── docker-compose.yml
└── README.md
```
The source files (`app.js` and `package.json`) are retained in each
service folder. The Dockerfiles, Compose file, and README are added for
containerization and documentation.
3. Dockerfile Creation
Create a file named `Dockerfile` in each service directory. The
application is started directly with Node.js using `node app.js`; an
`npm start` script is not required.
3.1 User Service --- `user-service/Dockerfile`
``` dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```
3.2 Product Service --- `product-service/Dockerfile`
``` dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3001
CMD ["node", "app.js"]
```
3.3 Order Service --- `order-service/Dockerfile`
``` dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3002
CMD ["node", "app.js"]
```
3.4 Gateway Service --- `gateway-service/Dockerfile`
``` dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3003
CMD ["node", "app.js"]
```
3.5 Dockerfile Instructions
---
Instruction                         Purpose
---
`FROM node:20-alpine`               Uses a lightweight Node.js base
image
`WORKDIR /app`                      Sets the working directory inside
the image
`COPY package*.json ./`             Copies package manifest and lock
file, if present
`RUN npm install`                   Installs application dependencies
during image build
`COPY . .`                          Copies the service source code into
the image
`EXPOSE`                            Documents the port used by the
application
`CMD ["node", "app.js"]`            Starts the Node.js application
directly when the container runs
Important: `RUN npm install` is executed while building the image to
install dependencies. This is different from `npm start`. The runtime
command is `node app.js`.
4. Add `.dockerignore`
Create a `.dockerignore` file in each service folder with the following
contents:
``` text
node_modules
npm-debug.log
.git
.env
```
This excludes local dependencies, Git metadata, debug logs, and local
environment files from the Docker build context. Do not place secrets in
the image.
5. Docker Compose Configuration
Create `docker-compose.yml` in the root of the `submission` directory:
``` yaml
services:
  user-service:
    build:
      context: ./user-service
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    networks:
      - microservices-network

  product-service:
    build:
      context: ./product-service
      dockerfile: Dockerfile
    ports:
      - "3001:3001"
    networks:
      - microservices-network

  order-service:
    build:
      context: ./order-service
      dockerfile: Dockerfile
    ports:
      - "3002:3002"
    networks:
      - microservices-network

  gateway-service:
    build:
      context: ./gateway-service
      dockerfile: Dockerfile
    ports:
      - "3003:3003"
    networks:
      - microservices-network
    depends_on:
      - user-service
      - product-service
      - order-service

networks:
  microservices-network:
    driver: bridge
```
5.1 Compose Configuration Explanation
`services`: Defines the four microservices.
`build.context`: Specifies the directory containing the service
source code and Dockerfile.
`dockerfile`: Identifies the Dockerfile to use for building the
image.
`ports`: Maps a Windows host port to the corresponding container
port.
`networks`: Connects the services to the same Docker network.
`depends_on`: Starts the backend service containers before the
Gateway container. It does not, by itself, guarantee that the
backend applications are ready to receive requests.
`driver: bridge`: Creates a shared bridge network for the
containers.
Within the Compose network, services should communicate using Compose
service names, not `localhost`. For example, the Gateway can reach the
User Service at `http://user-service:3000` if that is the URL expected
by its source code.
6. Build and Run the Application
6.1 Open the Correct Directory
Open PowerShell in VS Code and change to the directory containing
`docker-compose.yml`:
``` powershell
cd "C:\path\to\Microservices\submission"
```
Replace the example path with the actual location on your computer.
Confirm that the Compose file and four service directories are present:
``` powershell
Get-ChildItem
```
6.2 Check Docker
Start Docker Desktop, wait until the Docker Engine is running, and
execute:
``` powershell
docker version
```
The command should show both Docker Client and Server information.
6.3 Validate the Compose File
``` powershell
docker compose config
```
This checks whether Docker Compose can parse the configuration.
6.4 Build All Four Images
``` powershell
docker compose build
```
Docker builds one image for each service using its Dockerfile.
6.5 Start All Services
``` powershell
docker compose up -d
```
Alternatively, build and start in one command:
``` powershell
docker compose up --build -d
```
The `-d` option runs the containers in detached mode, in the background.
7. Verify Containers and Images
Check the Compose services:
``` powershell
docker compose ps
```
Check all running containers:
``` powershell
docker ps
```
Check all Docker images:
``` powershell
docker images
```
Expected service ports:
Service             Host port   Container port
---
User Service             3000             3000
Product Service          3001             3001
Order Service            3002             3002
Gateway Service          3003             3003
All four services should remain running. If a service exits, inspect its
logs before making changes.
8. Test the Services
The following endpoints are examples based on the application routes
discussed during the activity. Use the actual routes defined in each
service's `app.js` if they differ.
8.1 Health Endpoints
Open these URLs in a browser, or test them with PowerShell:
``` powershell
Invoke-RestMethod http://localhost:3000/health
Invoke-RestMethod http://localhost:3001/health
Invoke-RestMethod http://localhost:3002/health
Invoke-RestMethod http://localhost:3003/health
```
8.2 Service API Endpoints
``` powershell
Invoke-RestMethod http://localhost:3000/users
Invoke-RestMethod http://localhost:3001/products
Invoke-RestMethod http://localhost:3002/orders
```
8.3 Test Backend Services Through the Gateway
``` powershell
Invoke-RestMethod http://localhost:3003/api/users
Invoke-RestMethod http://localhost:3003/api/products
Invoke-RestMethod http://localhost:3003/api/orders
```
These Gateway requests test whether the Gateway can communicate with the
backend services over the shared Docker network. The route paths must
match the Gateway application's actual routes.
8.4 Create an Order Through the Gateway (if supported by the source code)
Example PowerShell request:
``` powershell
$body = @{
    userId = 1
    productId = 1
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:3003/api/orders" `
    -Method POST `
    -ContentType "application/json" `
    -Body $body
```
The request body and endpoint must match the Order Service and Gateway
implementation.
9. Logs and Troubleshooting
View logs for all services:
``` powershell
docker compose logs
```
View logs for one service:
``` powershell
docker compose logs user-service
docker compose logs product-service
docker compose logs order-service
docker compose logs gateway-service
```
Follow logs continuously:
``` powershell
docker compose logs -f
```
Check containers, including stopped containers:
``` powershell
docker compose ps -a
```
Common Problems
---
Problem                             Checks and possible action
---
Docker daemon unavailable           Start Docker Desktop and verify with
`docker version`
Compose configuration error         Run `docker compose config` and check
YAML indentation and service paths
Image build failure                 Check the Dockerfile, `package.json`,
package lock file, and build output
Container exits                     Run
`docker compose logs <service-name>`
to find the application error
Port already in use                 Find and stop the process using the
host port, or choose another host port
Gateway cannot reach a backend      Check that all services share the
Compose network and that Gateway uses
service names rather than `localhost`
Connection refused after startup    Check application startup logs and
confirm the server listens on
`0.0.0.0` inside the container
Endpoint returns 404                Check the actual route paths in the
service's `app.js`
For Docker port mapping to work, each Node.js server should listen on
`0.0.0.0` inside its container. For example, the User Service should use
its configured port:
``` javascript
app.listen(3000, '0.0.0.0', () => {
  console.log('User Service running on port 3000');
});
```
Use the corresponding port for the other services.
10. Stop and Restart Services
Stop and remove the Compose containers and network:
``` powershell
docker compose down
```
Start the existing services again:
``` powershell
docker compose up -d
```
Rebuild images and start services after making Dockerfile or source
changes:
``` powershell
docker compose up --build -d
```
`docker compose down` does not normally delete the built images or named
volumes.
11. Screenshots for Documentation and Submission
Capture screenshots using Windows Snipping Tool (`Win + Shift + S`) and
add them to the project documentation or submission folder.
Recommended evidence:
VS Code Explorer showing all four service folders and Dockerfiles.
`docker-compose.yml` showing all services, port mappings, and the
shared network.
Successful output from `docker compose build`.
`docker compose ps` showing all four services running.
`docker images` showing the images built for the services.
Successful User Service endpoint response.
Successful Product Service endpoint response.
Successful Order Service endpoint response.
Successful Gateway endpoint responses showing backend communication.
Use real screenshots from your own run. Do not include screenshots that
imply a test passed if it has not been performed.
12. GitHub Fork and Push
Open the original assignment repository on GitHub.
Click Fork to create your own copy.
Make sure the completed `submission` directory is inside your local
repository.
Check the current branch and remote:
``` powershell
git branch
git remote -v
git status
```
If required, set the remote URL to your own fork:
``` powershell
git remote set-url origin https://github.com/YOUR-USERNAME/YOUR-FORK.git
```
Replace the example URL with your actual fork URL.
Add and commit the changes:
``` powershell
git add .
git commit -m "Complete microservices Docker Compose assignment"
```
Push the branch. Replace `main` if your current branch has a
different name:
``` powershell
git push -u origin main
```
Include your actual fork URL in the assignment submission.
13. Create the ZIP File
From the parent directory that contains `submission`, run:
``` powershell
Compress-Archive `
  -Path ".\submission" `
  -DestinationPath ".\Microservices-Submission.zip" `
  -Force
```
Verify that the ZIP file was created:
``` powershell
Get-Item .\Microservices-Submission.zip
```
The ZIP should contain the `submission` folder with all four service
folders, Dockerfiles, `docker-compose.yml`, and `README.md`.
14. Final Assignment Checklist
---
Requirement                                  Marks Evidence
---
Dockerfile creation                             15 Four Dockerfiles with
base image, working
directory, dependency
installation, exposed
port, and valid CMD
Docker Compose                                  15 Four services,
configuration                                      correct port
mappings, and shared
bridge network
Local testing and                               10 Containers running
validation                                         and service endpoints
tested
Documentation                                   10 Setup instructions,
tests,
troubleshooting, and
real screenshots
Total                                   50 Completed project and
evidence
15. Conclusion
The activity containerizes the User, Product, Order, and Gateway Node.js
services using individual Dockerfiles. Docker Compose builds and runs
the services together and connects them through a shared bridge network.
The services are tested through host port mappings and
Gateway-to-backend requests.
The application is started directly using `CMD ["node", "app.js"]` in
each Dockerfile. An `npm start` script is not required.