![LinkTracker — API serverless de seguimiento de clics por AnduxTech](./LinkTracker_banner.png)

<p align="center"><a href="./README.md">English</a> · <strong>Español</strong></p>

# LinkTracker

**Backend serverless para registrar eventos de interacción con enlaces.**

LinkTracker es un proyecto independiente de portafolio desarrollado bajo [AnduxTech](https://github.com/AnduxTech). Explora la captura de eventos, la infraestructura en la nube y el almacenamiento estructurado de datos mediante Python y AWS.

Su propósito es recibir una solicitud HTTP que representa una interacción con un enlace, asociarla con un identificador y almacenar el evento en DynamoDB para su posterior análisis.

> **Estado del proyecto:** Prototipo en desarrollo. La implementación y la configuración de infraestructura están presentes en este repositorio; no se ha verificado un despliegue público operativo, la aprobación de pruebas ni su preparación para producción.

## Alcance implementado

- Endpoint HTTP para registrar eventos de clic.
- Función Lambda en Python que utiliza Boto3 para escribir registros en DynamoDB.
- Marcas temporales e identificadores de enlaces.
- Clave primaria compuesta en DynamoDB e índice secundario organizado por URL.
- Marcas de expiración por registro y configuración TTL habilitada en DynamoDB.
- Infraestructura definida mediante Serverless Framework y AWS CloudFormation.
- Permiso IAM de la función limitado a la escritura de registros en la tabla del proyecto.

El endpoint actual registra eventos cuando recibe una solicitud y devuelve JSON. No redirige visitantes, acorta URL, detecta automáticamente clics en páginas externas ni proporciona un panel de analítica.

## Arquitectura

```mermaid
flowchart TD
    A["Cliente o solicitud de prueba"] -->|"GET /track"| B["Amazon API Gateway<br/>HTTP API"]
    B --> C["AWS Lambda<br/>Python 3.11"]
    C -->|"PutItem mediante Boto3"| D[("Amazon DynamoDB<br/>Tabla de clics")]
    C -->|"Respuesta JSON"| B
    B -->|"Respuesta HTTP"| A
    D --- E["Índice secundario de URL"]
    D --- F["Expiración TTL"]
```

El diagrama representa los recursos y el flujo de solicitudes descritos en los archivos fuente, no un despliegue operativo verificado independientemente.

## Stack tecnológico

| Componente | Tecnología |
| --- | --- |
| Lenguaje | Python 3.11 |
| SDK de AWS | Boto3 |
| Entrada HTTP | Amazon API Gateway (HTTP API) |
| Cómputo | AWS Lambda |
| Almacenamiento | Amazon DynamoDB |
| Infraestructura como código | Serverless Framework v3 · CloudFormation |

## Configuración de infraestructura

El archivo [serverless.yml](./serverless.yml) define los siguientes parámetros.

| Parámetro | Valor configurado |
| --- | --- |
| Servicio | `link-tracker` |
| Entorno predeterminado | `dev` |
| Región de AWS | `us-east-1` |
| Memoria Lambda | 256 MB |
| Tiempo máximo de ejecución | 6 segundos |
| Modo de facturación DynamoDB | `PAY_PER_REQUEST` |
| Nombre predeterminado de la tabla | `link-tracker-dev-clicks` |
| Periodo de expiración | 90 días |
| Handler | `handler.track_click` |

El nombre de la tabla depende del servicio y del entorno de despliegue. La función recibe `TABLE_NAME` y `TTL_DAYS` mediante variables de entorno.

## Referencia de la API

### Registrar un evento — `GET /track`

| Parámetro de consulta | Comportamiento |
| --- | --- |
| `url` | URL del enlace. El handler elimina espacios al inicio y final, pero no valida el valor. Debe utilizarse una URL no vacía, porque este atributo también es clave de un índice secundario. |
| `linkId` | Identificador del enlace. El handler utiliza `default` si está ausente o vacío. |

Solicitud ilustrativa con endpoint de referencia y datos ficticios:

```text
GET /track?linkId=demo-01&url=https%3A%2F%2Fexample.com%2Fdemo
```

Tras una escritura exitosa, el handler devuelve HTTP 200 con una respuesta de estructura similar a la siguiente. Es un ejemplo ilustrativo, no un resultado de prueba capturado.

```json
{
  "ok": true,
  "linkId": "demo-01",
  "url": "https://example.com/demo",
  "storedAt": "2026-01-01T12:00:00Z"
}
```

La función actual no incluye una rama específica de gestión de errores para solicitudes inválidas o fallos de la base de datos. La validación y las respuestas de error explícitas son mejoras previstas.

## Modelo de datos

El handler construye registros con los siguientes atributos.

| Atributo | Propósito |
| --- | --- |
| `pk` | Clave de partición: `LINK#<linkId>` |
| `sk` | Clave de ordenamiento: `TS#<epoch_milliseconds>` |
| `url` | URL recibida |
| `userAgent` | Cabecera User-Agent, cuando está disponible |
| `ip` | IP de origen reportada en el contexto de la solicitud |
| `ttl` | Marca de expiración en segundos Unix |

El índice secundario global `url-index` utiliza `url` como clave de partición y `sk` como clave de ordenamiento, con proyección de todos los atributos. El handler actual no expone un endpoint de consulta o analítica.

La infraestructura habilita TTL sobre el atributo `ttl`. La expiración predeterminada es de 90 días; la eliminación física es asíncrona y puede ocurrir posteriormente.

## Estructura del repositorio

```text
link-tracker/
├── handler.py               # Handler Lambda y registro de eventos
├── serverless.yml           # Recursos AWS y configuración de la función
├── requirements.txt         # Dependencias de Python
├── .gitignore               # Exclusiones de archivos locales
├── LinkTracker_banner.png   # Portada del proyecto AnduxTech
├── README.md                # Documentación en inglés
└── README.es.md             # Documentación en español
```

## Configuración de desarrollo

El repositorio declara la versión mayor 3 de Serverless Framework. Los comandos siguientes se proponen para revisar el proyecto; no se han ejecutado contra este repositorio.

Requisitos: Git, Python 3.11, Node.js/npm, una instalación compatible de Serverless Framework v3 y una identidad de desarrollo AWS configurada correctamente si se necesitan resolver variables de AWS. Utiliza una cuenta o rol independiente para desarrollo y no publiques credenciales.

```bash
git clone https://github.com/AnduX100/link-tracker.git
cd link-tracker
python -m venv .venv
```

Activa el entorno:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- Linux/macOS: `source .venv/bin/activate`

```bash
python -m pip install -r requirements.txt
npx serverless@3 --version
npx serverless@3 package --stage dev --region us-east-1
```

Revisa el paquete de despliegue generado y la infraestructura resuelta antes de intentar desplegar en AWS. La configuración actual de empaquetado incluye el handler y el archivo de dependencias; confirma que todas las dependencias de ejecución estén disponibles en el entorno Lambda de destino.

**No se recomienda el despliegue público hasta corregir los aspectos de validación y privacidad indicados a continuación.** Un despliegue en AWS puede crear recursos facturables y un endpoint accesible puede generar costes según las solicitudes que reciba. No se publica un endpoint activo en esta documentación.

## Seguridad, privacidad y limitaciones conocidas

- Validar la URL y limitar su formato y longitud. Las cadenas vacías no son válidas como claves de índices de DynamoDB.
- El código actual recoge la IP de origen y el User-Agent y registra el elemento completo en los logs. Minimizar la recopilación, evitar registrar valores sensibles y utilizar únicamente datos ficticios para demostraciones.
- La ruta HTTP no tiene un autorizador configurado; la política CORS permisiva no equivale a autenticación. Revisar controles de acceso y prevención de abuso antes del uso público.
- La clave de ordenamiento utiliza marcas temporales en milisegundos; eventos simultáneos para un mismo enlace podrían compartir clave y sobrescribirse. Considerar un identificador único por evento.
- Verificar el empaquetado de dependencias, la gestión de errores, la configuración IAM, la retención de logs y el comportamiento del despliegue.

## Hoja de ruta

- [ ] Validar y normalizar los parámetros de solicitud.
- [ ] Añadir respuestas de error estructuradas y logs que preserven la privacidad.
- [ ] Minimizar los datos personales almacenados y definir una retención adecuada.
- [ ] Añadir identificadores únicos por evento y pruebas automatizadas.
- [ ] Evaluar controles de acceso y límites de solicitudes.
- [ ] Implementar endpoints de agregación de solo lectura y una visualización analítica opcional.
- [ ] Verificar el despliegue y publicar una demostración segura.

## Referencias técnicas

- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [HTTP APIs de Amazon API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [API PutItem de DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_PutItem.html)
- [TTL de DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
- [Serverless Framework — package](https://www.serverless.com/framework/docs/providers/aws/cli-reference/package)

## Autor

**Jorge Alejandro Marín Gallego** (Alejandro Marín) · Colombia  
Fundador de [AnduxTech](https://github.com/AnduxTech).

[Perfil de GitHub](https://github.com/AnduX100) · [AnduxTech](https://github.com/AnduxTech)

<p align="center"><sub>AnduxTech · From Circuits to Code.</sub></p>
