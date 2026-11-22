# TecnoMarket · Frontend

Aplicación web de **TecnoMarket**, una tienda en línea de productos tecnológicos construida con arquitectura de microservicios en AWS. Permite a un cliente iniciar sesión, revisar el catálogo, comprar y consultar sus pedidos, y a un administrador gestionar productos y la topología de mensajería.

Proyecto académico · Desarrollo Cloud Native I (Duoc UC).

## Repositorios del proyecto

| Componente | Repositorio |
| --- | --- |
| Pedidos | [Tecnomarket-backend](https://github.com/ClaudioCastiDev/Tecnomarket-backend) |
| Productos y stock | [Tecnomarket-productos](https://github.com/ClaudioCastiDev/Tecnomarket-productos) |
| Mensajería y administración de RabbitMQ | [Tecnomarket-mensajeria](https://github.com/ClaudioCastiDev/Tecnomarket-mensajeria) |
| **Frontend** (este repositorio) | [Tecnomarket-frontend](https://github.com/ClaudioCastiDev/Tecnomarket-frontend) |

## Funcionalidades

- **Inicio de sesión y registro** con Amazon Cognito.
- **Catálogo** de productos con su stock actualizado.
- **Compra** directamente desde el catálogo.
- **Mis pedidos**, filtrados por el usuario autenticado.
- **Mi cuenta**, con los datos del usuario.
- **Administración** (solo para el grupo `admin`): gestión de productos y administración de la mensajería.

Tras una compra, el catálogo vuelve a consultar el stock y muestra la disminución. La interfaz tiene un enfoque comercial: no muestra información técnica al cliente.

## Autenticación

El inicio de sesión usa **OpenID Connect con Amazon Cognito**, con el flujo **Authorization Code con PKCE** (`code_challenge_method=S256`), más `state` y `nonce`. La aplicación está registrada como cliente público en Cognito, por lo que no guarda ningún secreto.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend Angular
    participant C as Amazon Cognito
    participant G as API Gateway

    U->>F: Inicia sesión
    F->>C: Redirección con code_challenge (S256), state y nonce
    C->>U: Formulario de login / registro
    U->>C: Credenciales
    C->>F: Redirección con authorization code
    F->>C: Canje del code + code_verifier
    C-->>F: Access token (JWT)
    F->>G: Petición con Authorization: Bearer
    G-->>F: Respuesta (401 si el token no es válido)
```

Piezas en el cliente:

- **Guard:** protege las vistas privadas; sin sesión, no se accede a ellas.
- **Interceptor HTTP:** adjunta el access token en cada llamada al API Gateway.
- **Roles y scopes:** se leen desde los claims del token (el grupo llega en `cognito:groups`) para mostrar u ocultar la sección de administración.

La seguridad real no depende del frontend: el token se valida en API Gateway y de nuevo en cada microservicio. Un cliente que intenta una operación de administrador recibe **403**.

## Arquitectura

```mermaid
flowchart LR
    FE["Frontend Angular"] -- "OIDC + PKCE" --> COG["Amazon Cognito"]
    FE -- "JWT" --> GW["AWS API Gateway"]
    GW --> PED["Pedidos"]
    GW --> PROD["Productos"]
    GW --> MSG["Mensajería (admin)"]
```

El frontend solo habla con el API Gateway; nunca llama directamente a los microservicios.

## Stack

Angular 22 · TypeScript · OpenID Connect (Amazon Cognito) · Vitest

## Ejecución local

Requisitos: Node.js y npm. Para iniciar sesión se necesita el user pool de Cognito y el API Gateway del proyecto (ver Configuración).

```bash
npm install
ng serve
```

La aplicación queda disponible en `http://localhost:4200`.

### Configuración

La aplicación necesita los parámetros de Cognito (dominio, client ID y URIs de redirección y de cierre de sesión) y la URL base del API Gateway. El API Gateway solo acepta peticiones del origen configurado en su CORS, y Cognito solo redirige a las URIs registradas para el cliente de la aplicación.

## Pruebas

```bash
npm test
```

13 pruebas con Vitest sobre el comportamiento del frontend.

Resultado conjunto de los cuatro repositorios: 98 pruebas automatizadas, 0 fallos.

## Estado del despliegue

El frontend se ejecuta actualmente en local (`localhost:4200`); el backend sí está desplegado en AWS (EC2, RDS, Cognito y API Gateway). Publicarlo en la nube está propuesto con Amazon S3 o AWS Amplify Hosting. Para ello habría que agregar el nuevo origen al CORS del API Gateway y a las URIs de redirección de Cognito.

> El proyecto corre en AWS Academy Learner Lab, entorno que detiene los recursos al finalizar cada sesión, por lo que no hay una URL pública permanente.

## Autores

Claudio Castillo · [GitHub](https://github.com/ClaudioCastiDev) · [LinkedIn](https://www.linkedin.com/in/claudiocastillo-)
Santiago Lopez
