# 🏔️ Race Events Platform

Plataforma web para la organización y gestión de competiciones de carreras de montaña: inscripción de atletas, consulta de resultados, y administración de competiciones, sponsors y puntos de control.

> Proyecto académico en equipo (4 personas) — asignatura *Diseño e Implementación de Sistemas de Información*, Universitat Jaume I.

## 🧑‍💻 Mi rol en el proyecto

- Diseño lógico de la base de datos
- Sitemap y arquitectura de navegación
- Diseño UI/UX
- Documentación técnica del proyecto

## ⚙️ Funcionalidades

- Registro y gestión de participantes en carreras
- Consulta pública de resultados (sin necesidad de registro)
- Rol de **promotor**: creación y administración de competiciones, carreras y sponsors
- Gestión de puntos de control y registro de tiempos
- Sistema de solicitudes previas para empresas externas

## 🛠️ Stack técnico

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

Arquitectura en capas (Controller → DAO → RowMapper) sobre Spring JDBC, con validadores dedicados por entidad y plantillas Thymeleaf para la interfaz.

## ▶️ Cómo ejecutarlo

Requiere PostgreSQL y variables de entorno `DB`, `USER`, `PASS` con los datos de conexión (ver `application.properties`).

```bash
mvn spring-boot:run

