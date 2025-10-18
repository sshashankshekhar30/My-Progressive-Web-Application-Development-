# PWA Spring Boot + MySQL — GitHub-style Repo

A minimal, working Progressive Web App (PWA) using **Java + Spring Boot** backend and **MySQL** with the frontend served from Spring Boot's `resources/static` folder. Clone this structure to get a full-stack, installable offline-capable web app.

---

## Repository structure

```
pwa-springboot-mysql/
├── README.md
├── pom.xml
├── src/
│   └── main/
│       ├── java/com/example/pwa/
│       │   ├── PwaApplication.java
│       │   ├── controller/UserController.java
│       │   ├── model/User.java
│       │   ├── repository/UserRepository.java
│       │   └── service/UserService.java
│       └── resources/
│           ├── application.properties
│           └── static/
│               ├── index.html
│               ├── app.js
│               ├── style.css
│               ├── manifest.json
│               ├── service-worker.js
│               └── icons/
│                   ├── icon-192.png  (placeholder)
│                   └── icon-512.png  (placeholder)
└── sql/
    └── init.sql
```

---

## README.md

````markdown
# PWA Spring Boot + MySQL

Minimal Progressive Web App using Spring Boot (Java) as backend, MySQL as database and a static PWA frontend.

## Quick start (local)

1. Install MySQL and create database:
   ```sql
   CREATE DATABASE pwa_app;
   -- or run `sql/init.sql` provided
````

2. Update credentials in `src/main/resources/application.properties`.
3. Build & run:

   ```bash
   mvn clean package
   mvn spring-boot:run
   ```
4. Open: [http://localhost:8080](http://localhost:8080)

## Features

* REST API (CRUD for `User`)
* Frontend served from Spring Boot static resources
* PWA features: manifest, service worker, offline cache, installable

## Deploy

* Build jar and deploy to any Java 11+ server, or containerize.

```
```

---

## pom.xml (essential dependencies)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>pwa-springboot-mysql</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.0</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## src/main/java/com/example/pwa/PwaApplication.java

```java
package com.example.pwa;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class PwaApplication {
    public static void main(String[] args) {
        SpringApplication.run(PwaApplication.class, args);
    }
}
```

---

## src/main/java/com/example/pwa/model/User.java

```java
package com.example.pwa.model;

import jakarta.persistence.*;

@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    // constructors
    public User() {}
    public User(String name, String email) { this.name = name; this.email = email; }

    // getters & setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

---

## src/main/java/com/example/pwa/repository/UserRepository.java

```java
package com.example.pwa.repository;

import com.example.pwa.model.User;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {}
```

---

## src/main/java/com/example/pwa/service/UserService.java

```java
package com.example.pwa.service;

import com.example.pwa.model.User;
import com.example.pwa.repository.UserRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class UserService {
    private final UserRepository repo;

    public UserService(UserRepository repo) { this.repo = repo; }

    public List<User> getAll() { return repo.findAll(); }
    public User create(User u) { return repo.save(u); }
}
```

---

## src/main/java/com/example/pwa/controller/UserController.java

```java
package com.example.pwa.controller;

import com.example.pwa.model.User;
import com.example.pwa.service.UserService;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/users")
@CrossOrigin(origins = "*")
public class UserController {
    private final UserService service;

    public UserController(UserService service) { this.service = service; }

    @GetMapping
    public List<User> all() { return service.getAll(); }

    @PostMapping
    public User create(@RequestBody User user) { return service.create(user); }
}
```

---

## src/main/resources/application.properties

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/pwa_app?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080
```

---

## Frontend — src/main/resources/static/index.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <link rel="manifest" href="/manifest.json">
  <title>PWA Spring Boot Demo</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <header>
    <h1>PWA Users</h1>
  </header>

  <main>
    <form id="user-form">
      <input id="name" placeholder="Name" required />
      <input id="email" placeholder="Email" required />
      <button type="submit">Add User</button>
    </form>

    <ul id="user-list"></ul>
  </main>

  <script src="/app.js"></script>
</body>
</html>
```

---

## src/main/resources/static/style.css

```css
body { font-family: Arial, sans-serif; max-width: 720px; margin: 0 auto; padding: 16px; }
header { text-align: center; }
#user-list { list-style: none; padding: 0; }
#user-list li { padding: 8px 0; border-bottom: 1px solid #eee; }
form { display:flex; gap:8px; margin-bottom:16px; }
input { flex:1; padding:8px; }
button { padding:8px 16px; }
```

---

## src/main/resources/static/app.js

```javascript
const apiBase = '/api/users';

async function loadUsers() {
  try {
    const res = await fetch(apiBase);
    const users = await res.json();
    const list = document.getElementById('user-list');
    list.innerHTML = users.map(u => `<li>${u.name} — ${u.email}</li>`).join('');
  } catch (e) {
    console.error('Error loading users', e);
  }
}

async function addUser(e) {
  e.preventDefault();
  const name = document.getElementById('name').value.trim();
  const email = document.getElementById('email').value.trim();
  if(!name || !email) return;

  try {
    await fetch(apiBase, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ name, email }) });
    document.getElementById('user-form').reset();
    loadUsers();
  } catch(err) {
    console.error('Add user failed', err);
  }
}

document.getElementById('user-form').addEventListener('submit', addUser);
loadUsers();

// register service worker
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/service-worker.js').then(() => console.log('SW registered'));
}
```

---

## src/main/resources/static/manifest.json

```json
{
  "name": "PWA SpringBoot Demo",
  "short_name": "PWA-Demo",
  "start_url": ".",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#1976d2",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

---

## src/main/resources/static/service-worker.js

```javascript
const CACHE = 'pwa-v1';
const urlsToCache = ['/', '/index.html', '/style.css', '/app.js', '/manifest.json'];

self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE).then(cache => cache.addAll(urlsToCache))
  );
  self.skipWaiting();
});

self.addEventListener('activate', event => {
  event.waitUntil(self.clients.claim());
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(resp => resp || fetch(event.request))
  );
});
```

---

## sql/init.sql

```sql
CREATE DATABASE IF NOT EXISTS pwa_app;
USE pwa_app;

CREATE TABLE IF NOT EXISTS user (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(255),
  email VARCHAR(255)
);
```

---

## Notes & Next steps

* Replace `application.properties` credentials before running.
* Add HTTPS (required for many PWA features in production). For local dev Chrome allows `localhost` without HTTPS.
* Add better caching strategy (stale-while-revalidate) and fallback offline page.
* Consider adding authentication and paging for large datasets.

---

If you want, I can now:

* Generate a ready-to-run ZIP of this project structure, or
* Provide Dockerfile + docker-compose for one-command launch (MySQL + app), or
* Convert the frontend to a React or Vue app and show build steps.
