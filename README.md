# TecnoMarket · Frontend

Aplicación web de **TecnoMarket**, una tienda en línea de productos tecnológicos construida con arquitectura de microservicios en AWS. Permite a un cliente iniciar sesión, revisar el catálogo, comprar y consultar sus pedidos, y a un administrador revisar los datos de su sesión y su token para probar la API.

Proyecto académico · Desarrollo Cloud Native I (Duoc UC).

## Repositorios del proyecto

| Componente | Repositorio |
| --- | --- |
| Pedidos | [Tecnomarket-backend](https://github.com/ClaudioCastiDev/Tecnomarket-backend) |
| Productos y stock | [Tecnomarket-productos](https://github.com/ClaudioCastiDev/Tecnomarket-productos) |
| Mensajería y administración de RabbitMQ | [Tecnomarket-mensajeria](https://github.com/ClaudioCastiDev/Tecnomarket-mensajeria) |
| Clúster Kafka y administración de tópicos | [Tecnomarket-kafka-admin](https://github.com/ClaudioCastiDev/Tecnomarket-kafka-admin) |
| **Frontend** (este repositorio) | [Tecnomarket-frontend](https://github.com/ClaudioCastiDev/Tecnomarket-frontend) |

## Funcionalidades

- **Inicio de sesión y registro** con Amazon Cognito.
- **Catálogo** de productos con su stock actualizado.
- **Compra** directamente desde el catálogo.
- **Mis pedidos**, filtrados por el usuario autenticado, con su estado (`PENDIENTE`, `CONFIRMADO` o `RECHAZADO`).
- **Mi cuenta**, con los datos del usuario.
- **Administración** (solo para el grupo `admin`): datos de la sesión y token para probar la API. Las colas, exchanges y tópicos se administran con los microservicios de mensajería y kafka-admin (por ejemplo, desde Postman), no desde esta interfaz.

Tras una compra, el catálogo vuelve a consultar el stock y muestra la disminución. El estado del pedido lo actualiza el backend cuando productos informa el resultado por Kafka. La interfaz tiene un enfoque comercial: no muestra información técnica al cliente.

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

La seguridad real no depende del frontend: el token se valida en API Gateway y de nuevo en cada microservicio. Una petición sin token o con un token alterado recibe **401**, y un cliente que intenta una operación de administrador recibe **403**.

## Arquitectura

```mermaid
flowchart LR
    FE["Frontend Angular (Amplify)"] -- "OIDC + PKCE" --> COG["Amazon Cognito"]
    FE -- "JWT" --> GW["AWS API Gateway"]
    GW --> PED["Pedidos"]
    GW --> PROD["Productos"]
```

El frontend solo habla con el API Gateway; nunca llama directamente a los microservicios.

## Stack

Angular 22 · TypeScript · OpenID Connect (Amazon Cognito) · Vitest · AWS Amplify Hosting

## Ejecución local

Requisitos: Node.js y npm. Para iniciar sesión se necesita el user pool de Cognito y el API Gateway del proyecto (ver Configuración).

```bash
npm install
npm start
```

La aplicación queda disponible en `http://localhost:4200`.

### Configuración

- `src/environments/environment.ts` contiene los parámetros de Cognito (user pool, client ID y dominio) y la URL base del API Gateway.
- Las URIs de redirección y de cierre de sesión se calculan con `window.location.origin`, así que la misma compilación funciona en `localhost:4200` y en Amplify.
- Cognito solo redirige a las URIs registradas en el cliente de la aplicación, y el API Gateway solo acepta peticiones de los orígenes de su CORS. Ambos tienen registrados `http://localhost:4200` y la URL de Amplify.

## Pruebas

```bash
npm test
```

20 pruebas con Vitest sobre el comportamiento del frontend.

## Despliegue

El frontend está publicado en **AWS Amplify Hosting**, con HTTPS:

**https://main.da0hgqsc88kp8.amplifyapp.com**

1. Se compila con `npm run build`; el resultado queda en `dist/pedidos360-front/browser`.
2. El contenido de esa carpeta se sube a Amplify como `.zip` (despliegue manual, sin Git).
3. Una regla de reescritura (`200 Rewrite` hacia `/index.html`) hace que las rutas de Angular (`/pedidos`, `/admin`, etc.) funcionen al recargar la página o al volver de Cognito.
4. La URL de Amplify está registrada en Cognito (callback y cierre de sesión) y en el CORS del API Gateway.

Se usó Amplify porque Cognito exige HTTPS para cualquier URL de retorno que no sea `localhost`, y en AWS Academy Learner Lab CloudFront no está disponible.

> El proyecto corre en AWS Academy Learner Lab, que detiene los recursos al finalizar cada sesión. Mientras el laboratorio está apagado, la aplicación no funciona completa, porque el backend (EC2 y RDS) no responde.

## Autor

Claudio Castillo · [GitHub](https://github.com/ClaudioCastiDev) · [LinkedIn](https://www.linkedin.com/in/claudiocastilloh)