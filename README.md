# Microservices Containerization Using Docker and Docker Compose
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
3.5 Docker compose 

```


services:

  # User Service
  user-service:
    build:
      context: ./user-service
      dockerfile: Dockerfile
    container_name: user-container
    ports:
      - "3000:3000"
    networks:
      - microservices-network

  # Product Service
  product-service:
    build:
      context: ./product-service
      dockerfile: Dockerfile
    container_name: product-container
    ports:
      - "3001:3001"
    networks:
      - microservices-network

  # Order Service
  order-service:
    build:
      context: ./order-service
      dockerfile: Dockerfile
    container_name: order-container
    ports:
      - "3002:3002"
    networks:
      - microservices-network

  # Gateway Service
  gateway-service:
    build:
      context: ./gateway-service
      dockerfile: Dockerfile
    container_name: gateway-container
    ports:
      - "3003:3003"
    networks:
      - microservices-network
    depends_on:
      - user-service
      - product-service
      - order-service

# Shared Docker network
networks:
  microservices-network:
    driver: bridge


```
# Steps To Perform The Activity 

## Step 1 Run Docker Compose 
![Docker Compose Build](images/1.png)
## step 2 Docker images verification 
![Docker Compose Build](images/2.png)
## Step 3 Run all four images
![Docker Compose Build](images/3.png)
## Step 4 checking all services running
![Docker Compose Build](images/4.png)
## Step 5 Test All Application
![Docker Compose Build](images/5.png)
## Step 6 User Services
![Docker Compose Build](images/6.png)
## Step 7 Product Services
![Docker Compose Build](images/7.png)
## Step 8 Order Services

![Docker Compose Build](images/8.png)
## Step 9 Gateway services 

![Docker Compose Build](images/9.png)

## Step 10 check end points 
![Docker Compose Build](images/10.png)
![Docker Compose Build](images/11.png)
![Docker Compose Build](images/12.png)
![Docker Compose Build](images/13.png)




