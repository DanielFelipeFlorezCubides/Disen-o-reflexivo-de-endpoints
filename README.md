### 1. ¿Qué entiendes por “endpoint” en el contexto de una API?
Un "endpoint" o punto final por su traducción del inglés, en el entorno de una API literalmente hace referencia a la dirección única de un recurso o de una petición realizada por el cliente y ejecutar una acción del servidor.

### 2. ¿Cuál es la diferencia entre un endpoint público y uno privado?
La diferencia en este caso, básicamente es, quien tiene acceso a un recurso o acción y que requisitos debe cumplir para esto.

### 3. ¿Qué información de un usuario consideras confidencial y no debería exponerse?
Información sensible como lo son: sus datos personales, credenciales, el monitereo de como usa la aplicación, información de pago, etc.

Hay algunos datos confidenciales que la empresa usa para mejorar la experiencia de usuario como las famosas "cookies" pero es mas que nada por temas de negocio y no deben de exponerse.

### 4. ¿Por qué es importante definir bien los métodos HTTP (GET, POST, PUT/PATCH, DELETE) en cada endpoint?
Esto es crucial, porque es lo que le dice al cliente exactamente que accion se va a realizar sobre el recurso. Manteniendo asi una API clara, segura y consiste.

### 5. ¿Qué tipo de información requiere autenticación en este sistema?
Toda la información que este ligada directamente a un usuario especifico o que pueda afectar su seguridad o privacidad. Como:
- Datos personales de usuario
- Informacion financiera
- Datos de ubicación
- Información del conductor
- Configuraciones y acciones de cuenta

### 6. ¿Cómo manejarías la seguridad de la ubicación de conductores y pasajeros?
La seguridad sobre la ubicación para los actores de la app es un tema muy serio que debe ser tratado como tal.

Hay que tener en cuenta tres factores: transmisión, almacenamiento y control de acceso.

#### Transmisión
Hay que cifrar la información mientras se comunica con el backend y el frontend. Para esto, el protocolo HTTPS es requerido obligatoriamente. También se le pueden agregar tokens temporales, para que, por si alguno es robado no sea util por mucho tiempo y por ultimo tener en cuenta no enviar datos de más.

#### Almacenamiento
Encriptar la información en la base de datos, separar datos personales de los de ubicación y aparte, no guardar las ubicaciones, es decir, purgar datos antiguos para no dejar históricos.

#### Control de acceso
Autenticación obligatoria para que cualquier endpoint exponga la ubicación en tiempo real, autorización por rol ya sea un cliente, un conductor o un agente del personal de soporte técnico. Además de tokens únicos por cada sesión de viaje.

### 7. ¿Qué pasaría si un viaje es solicitado y no hay conductores disponibles? ¿Cómo debería responder la API?
La aplicación deberia devolver una respuesta predeterminada para este tipo de casos, por ejemplo, "no hay conductores disponibles, intente de nuevo en x segundos" o "no hay conductores disponibles en este momento, ¿Quieres programar el viaje para mas tarde?" 

Pero, como tal esta lógica se gestiona del lado del cuerpo de la respuesta y no tanto como una respuesta fallida de la api, es decir, la api recibe la solicitud correctamente por parte del cliente y deberia devolver 200, ya el algoritmo es el que se encarga de gestionar el caso.

### 8. ¿Cómo identificarías los recursos principales de esta aplicación?

#### 1. Actores principales
Estos son recursos porque tienen información propia y relaciones con otros objetos:
- Usuarios
- Pasajeros
- Conductores
- Vehículos (pertenecen a conductores)
- Métodos de pago

#### 2. Operaciones clave del negocio
Cada una de estas operaciones suele implicar recursos propios:
- Viajes (rides o trips)
- Estado: solicitado, aceptado, en curso, finalizado, cancelado.
- Información asociada: origen, destino, precio, ruta.
- Ubicaciones
- Posición en tiempo real del conductor.
- Direcciones guardadas del usuario.
- Tarifas
- Estimación antes del viaje.
- Cálculo final al terminar.

#### 3. Recursos de soporte
Son necesarios para el funcionamiento pero no son el núcleo del viaje:
- Calificaciones (ratings)
De pasajero a conductor.
De conductor a pasajero.
- Historial de viajes
- Notificaciones
- Promociones / Cupones

### 9. ¿Qué ventajas tendría versionar la API (por ejemplo, `/v1/...`) desde el inicio?
- Evitar romper integraciones al hacer cambios futuros.
- Mantener varias versiones en paralelo y retirar las viejas gradualmente.
- Dar claridad a desarrolladores sobre qué versión usan.
- Probar cambios sin afectar la versión estable.
- Facilitar soporte y manejo de bugs.

### 10. ¿Por qué es importante documentar las respuestas de error y no solo las exitosas?
- Evita confusión y suposiciones del cliente.
- Permite mostrar mensajes claros al usuario.
- Facilita depuración y soporte.
- Mantiene un formato consistente en toda la API.

# 🚖 Rides API

**Autor:** Daniel.  
**Versión:** v1.0  
**Fecha:** 11/08/2025  

API REST para la aplicación de transporte **Rides**, diseñada para conectar pasajeros y conductores de forma segura, eficiente y escalable.  
Incluye manejo de usuarios, viajes, pagos, calificaciones y notificaciones.

---

## 1. Preguntas iniciales

**1. ¿Cuál es el objetivo principal de esta API?**  
Facilitar la comunicación entre la app cliente y el servidor para gestionar viajes de transporte en tiempo real.

**2. ¿Quiénes son los usuarios principales?**  
Pasajeros, conductores y administradores.

**3. ¿Se requiere autenticación?**  
Sí. La mayoría de los endpoints requieren autenticación mediante **token JWT**, excepto algunos de consulta pública.

**4. ¿Cómo se garantiza la seguridad?**  
- HTTPS en todas las peticiones.
- Tokens de acceso con expiración corta.
- Roles y permisos definidos.
- Encriptación de datos sensibles.

---

## 2. Roles y permisos

| Rol           | Acciones permitidas |
|---------------|---------------------|
| **Pasajero**  | Registrarse, iniciar sesión, solicitar viajes, cancelar viajes, calificar conductor, ver historial de viajes, gestionar métodos de pago. |
| **Conductor** | Registrarse, iniciar sesión, aceptar viajes, actualizar ubicación, finalizar viajes, calificar pasajeros, gestionar vehículo. |
| **Administrador** | Gestionar usuarios, revisar reportes, aplicar sanciones, monitorear viajes, administrar tarifas. |

---

## 3. Recursos principales

- **users** → Usuarios (pasajeros y conductores)
- **vehicles** → Vehículos registrados por conductores
- **rides** → Viajes solicitados
- **payments** → Pagos y facturación
- **ratings** → Calificaciones
- **locations** → Ubicación en tiempo real
- **promotions** → Cupones y descuentos
- **notifications** → Mensajes y alertas

---

## 4. Tabla de endpoints

| Método | Endpoint | Descripción | Parámetros | Autenticación |
|--------|----------|-------------|------------|--------------|
| POST   | /v1/auth/register | Registrar un nuevo usuario | Body: {name, email, password, role} | Público |
| POST   | /v1/auth/login | Iniciar sesión | Body: {email, password} | Público |
| GET    | /v1/users/me | Ver perfil propio | Header: Bearer token | Requiere token |
| PATCH  | /v1/users/me | Actualizar perfil | Body: campos a modificar | Requiere token |
| POST   | /v1/vehicles | Registrar vehículo (solo conductores) | Body: {model, plate, color} | Rol: conductor |
| GET    | /v1/vehicles/{id} | Ver info de un vehículo | Path: id | Requiere token |
| POST   | /v1/rides | Solicitar un viaje | Body: {origin, destination, payment_method} | Rol: pasajero |
| GET    | /v1/rides/{id} | Ver estado de un viaje | Path: id | Requiere token |
| PATCH  | /v1/rides/{id}/accept | Aceptar un viaje | Path: id | Rol: conductor |
| PATCH  | /v1/rides/{id}/start | Iniciar viaje | Path: id | Rol: conductor |
| PATCH  | /v1/rides/{id}/finish | Finalizar viaje | Path: id | Rol: conductor |
| PATCH  | /v1/rides/{id}/cancel | Cancelar viaje | Path: id, Body: {reason} | Rol: pasajero/conductor |
| GET    | /v1/rides/history | Historial de viajes | Query: {limit, page} | Requiere token |
| POST   | /v1/ratings | Calificar viaje | Body: {ride_id, score, comment} | Requiere token |
| POST   | /v1/payments | Registrar pago | Body: {ride_id, method, amount} | Requiere token |
| GET    | /v1/promotions | Listar promociones activas | - | Requiere token |
| POST   | /v1/locations/update | Actualizar ubicación en tiempo real | Body: {lat, lng} | Rol: conductor |
| GET    | /v1/locations/driver/{ride_id} | Ubicación del conductor asignado | Path: ride_id | Rol: pasajero |
| GET    | /v1/admin/users | Listar todos los usuarios | Query: {role, status} | Rol: administrador |
| DELETE | /v1/admin/users/{id} | Eliminar usuario | Path: id | Rol: administrador |

---

## 5. Flujos de uso

### **Flujo 1: Solicitar y completar un viaje**
1. Pasajero llama a `POST /v1/rides` → Servidor busca conductor.
2. Conductor recibe notificación y acepta → `PATCH /v1/rides/{id}/accept`.
3. Conductor inicia viaje → `PATCH /v1/rides/{id}/start`.
4. Conductor finaliza viaje → `PATCH /v1/rides/{id}/finish`.
5. Pasajero paga → `POST /v1/payments`.

---

### **Flujo 2: Cancelación con reembolso parcial**
1. Pasajero llama a `PATCH /v1/rides/{id}/cancel` con motivo.
2. Servidor calcula penalización.
3. Servidor procesa devolución parcial → `POST /v1/payments`.

---

### **Flujo 3: Calificación**
1. Tras finalizar el viaje, pasajero y conductor reciben prompt.
2. Ambos envían `POST /v1/ratings` con puntuación y comentario.
3. Servidor almacena y actualiza reputación.

---

## 6. Decisiones de diseño

- **Versionado desde inicio** (`/v1`) para evitar romper integraciones.
- **Roles y permisos claros** para separar responsabilidades.
- **Seguridad** con JWT, HTTPS y cifrado de datos sensibles.
- **Manejo de errores consistente** en JSON.
- **Privacidad de ubicación**: coordenadas exactas solo para viaje activo.

---

## 7. Manejo de errores

Formato estándar:
```json
{
  "error_code": "STRING",
  "message": "Descripción legible",
  "timestamp": "2025-08-11T16:00:00Z"
}
```
```
Errores comunes:
Código HTTP	error_code	Situación
400	INVALID_PARAMS	Datos faltantes o inválidos
401	UNAUTHORIZED	Token inválido o ausente
403	FORBIDDEN	El rol no tiene permiso
404	NOT_FOUND	Recurso no encontrado
409	NO_DRIVERS_AVAILABLE	No hay conductores en el área
```
## 8. Propuestas de mejora

- Integrar chat en tiempo real entre pasajero y conductor.
- Soporte para viajes programados.
- Sistema de recompensas y puntos para usuarios frecuentes.
- Integración con transporte público como opción combinada.
- Soporte para múltiples paradas en un mismo viaje.