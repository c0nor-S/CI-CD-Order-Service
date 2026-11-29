Order Service

SpringBoot Order Service For CICD-1 Lab 1.

- Port: 8082
- Swagger : http://localhost:8082/swagger-ui/index.html
- Endpoints: /orders
- Orders Are Stores In A Temporary List<>.

productId refers to a product owned by the Catalog Service. There is currently no network call between the services.

Related Repository

Catalog Service: [<CATALOG-REPOSITORY-LINK>](https://github.com/c0nor-S/CI-CD-CatalogService)

- BRANCHES
Lab 1 - Branch : Lab1-Service-Boundaries
Lab 2 - Branch : Lab2-JPA-H2A
Lab 3 - Branch : Lab3-OpenFeign-Config
Lab 4 - Branch : Lab4-SQL-Fiddle
Lab 7 - Branch : Lab7-Docker

SQL & Normalisation
- Final db<>fiddle session: https://dbfiddle.uk/T7P385bU
This Fiddle Contains The Completed SQL Queries And The Written Answers As SQL Comments.

## Lab 7 - Docker

![Catalog and Order Docker images](images/docker-image.png)

Product I got back after compose down/up: ID 1, name apple.

### Reflection

**Why Must A Maven Package Run Before The Docker Build ?**
Because Docker doesn't build the code, it just copies the JAR file from the target folder. So I need to run Maven package first to make the JAR, or there is nothing to copy.

**What is the difference between an image and a running container?**
An image is like a saved package of my app. A container is when that image is actually running. One image can be used to start many containers.

**What does 8082:8082 mean? Does EXPOSE 8082 alone make the app accessible from Windows?**
It connects port 8082 on my PC to port 8082 in the container. EXPOSE doesn't open the port, it just shows which port the app uses. I still need -p to open it to my PC.

**Why might a Feign request to localhost:8081 fail when Order runs in its own container?**
Inside a container, localhost means that same container. Catalog isn't running inside the Order container, so the call can't find it.

**Why did the Catalog Product survive docker compose down and up -d? What would happen with an in-memory H2 database?**
The database is saved in a Docker volume. compose down deletes the container but keeps the volume, so the new container still had my product (Apple). With in-memory H2 the data would be lost once the container stopped.
