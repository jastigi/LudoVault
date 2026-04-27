# LudoVault - Aplicación de Gestión de Ludoteca

LudoVault es una plataforma web orientada a la gestión de ludotecas para usuarios particulares, clubes y asociaciones lúdicas. Permite administrar un catálogo de juegos, gestionar copias físicas y realizar préstamos.

## Tecnologías Principales
- **Frontend:** Angular
- **Backend:** Java, Spring Boot (Microservicios)
- **Base de Datos:** MySQL
- **Autenticación:** Keycloak (OAuth2 / OIDC)
- **Integración BGG:** BoardGameGeek XML API2

## Estructura del Monorepositorio
- `/frontend`: Aplicación cliente en Angular.
- `/backend/api-gateway`: Spring Cloud Gateway.
- `/backend/discovery-server`: Netflix Eureka para el registro de servicios.
- `/backend/game-service`: Microservicio de catálogo e integración BGG.
- `/backend/library-service`: Microservicio de gestión de préstamos e inventario físico.
- `/backend/user-service`: Perfiles de usuario y gestión de clubes/asociaciones.
- `/docker-compose.yml`: Infraestructura local (MySQL y Keycloak).

## Arranque Rápido

1. Levantar infraestructura local:
   ```bash
   docker-compose up -d
   ```
2. Acceder a Keycloak en `http://localhost:8080` (admin/admin).
3. Levantar Eureka Discovery Server y luego el API Gateway.
4. Levantar los microservicios restantes.
5. Iniciar Frontend (Angular) en el puerto `4200`.
