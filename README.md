# 🏥 ClinicaSpringBootVargas

Proyecto desarrollado en **Spring Boot 3.5.6** con **Maven** y **PostgreSQL**, que representa el dominio de una **Clínica Médica**.  
Su objetivo es modelar las entidades principales del sistema e implementar las relaciones **uno a uno (1:1)** usando JPA e Hibernate.

---

## 📘 Descripción general

El proyecto modela la estructura básica de una clínica médica con las siguientes entidades:

| Entidad | Descripción |
|----------|-------------|
| **Paciente** | Representa a cada persona atendida en la clínica. |
| **HistoriaClinica** | Contiene la información médica y antecedentes de un paciente. |
| **Medico** | Contiene la información profesional del médico. |
| **TarjetaProfesional** | Representa la licencia o tarjeta profesional del médico. |

---

## 🧩 Relaciones entre entidades

Se implementaron dos relaciones **uno a uno (1:1)**:

1. **Paciente ↔ HistoriaClinica**  
   - Cada paciente tiene una sola historia clínica.  
   - La clave foránea `paciente_id` está en la tabla `historias_clinicas`.

   ```java
   // HistoriaClinica.java (dueño de la relación)
   @OneToOne
   @JoinColumn(name = "paciente_id", unique = true, nullable = false)
   private Paciente paciente;

   // Paciente.java (lado inverso)
   @OneToOne(mappedBy = "paciente", fetch = FetchType.LAZY)
   private HistoriaClinica historiaClinica;
   ```

2. **Medico ↔ TarjetaProfesional**  
   - Cada médico posee una sola tarjeta profesional.  
   - La clave foránea `tarjeta_profesional_id` está en la tabla `medicos`.

   ```java
   // Medico.java (dueño de la relación)
   @OneToOne
   @JoinColumn(name = "tarjeta_profesional_id", unique = true, nullable = false)
   private TarjetaProfesional tarjetaProfesional;

   // TarjetaProfesional.java (lado inverso)
   @OneToOne(mappedBy = "tarjetaProfesional", fetch = FetchType.LAZY)
   private Medico medico;
   ```

---

## 🧠 Tecnologías utilizadas

- **Java 17 / JDK 24**
- **Spring Boot 3.5.6**
- **Maven**
- **Spring Data JPA / Hibernate**
- **PostgreSQL**
- **PgAdmin 4**
- **IntelliJ IDEA**

---

## ⚙️ Configuración de la base de datos

El proyecto está configurado para conectarse a una base de datos **PostgreSQL**.

### 📄 `application.properties`
Este archivo contiene la configuración general del proyecto y **activa el perfil `dev`**:

```properties
spring.application.name=ClinicaSpringBootVargas
spring.profiles.active=dev
```

### 📄 `application-dev.properties`
Este archivo contiene la configuración específica de conexión a la base de datos:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/clinica
spring.datasource.username=postgres
spring.datasource.password=TU_PASSWORD
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

> ✅ El archivo `application.properties` principal apunta al perfil `dev`, por lo tanto, al ejecutar la aplicación se usa automáticamente `application-dev.properties`.

---

## 🧰 Estructura del proyecto

```
com.example.clinicaSpringBootVargas
│
├── ClinicaSpringBootVargasApplication.java     # Clase principal
│
└── persistence
    └── entity
        ├── Paciente.java
        ├── HistoriaClinica.java
        ├── Medico.java
        └── TarjetaProfesional.java
```

---

## 🧩 Dependencias principales (`pom.xml`)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## 🧾 Cómo ejecutar el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu_usuario/ClinicaSpringBootVargas.git
   ```
2. Abre el proyecto en IntelliJ IDEA.
3. Asegúrate de tener PostgreSQL corriendo con la base `clinica` creada.
4. Ejecuta la clase principal:
   ```bash
   ClinicaSpringBootVargasApplication.java
   ```
5. Verifica las tablas generadas en PgAdmin:
   ```
   pacientes
   historias_clinicas
   medicos
   tarjetas_profesionales
   ```

---

## 📋 Autor

**José Vargas**  
Desarrollador en formación – Proyecto educativo Spring Boot  
📧 [Tu correo aquí]  
📅 Octubre 2025
