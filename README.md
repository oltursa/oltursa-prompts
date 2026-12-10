# Oltursa Prompts

Repositorio destinado a la administración, versionamiento y mantenimiento de los prompts utilizados por el chatbot de ventas de Oltursa.

## Objetivo

Centralizar las instrucciones del asistente virtual para facilitar su mantenimiento y actualización sin necesidad de modificar o desplegar el código fuente de Java cada vez que se realicen cambios en el comportamiento conversacional.

## Estructura del repositorio

```text
oltursa-prompts/
│
├── oltursa-ventas.md
└── README.md
```

### Archivos

| Archivo | Descripción |
|---|---|
| `oltursa-ventas.md` | Contiene las instrucciones principales del chatbot de ventas de Oltursa. |

## Ambientes

El repositorio utiliza ramas independientes para mantener separados los ambientes de pruebas y producción.

| Ambiente | Rama | Descripción |
|---|---|---|
| Test | `pruebas` | Permite validar modificaciones del prompt antes de su publicación. |
| Producción | `main` | Contiene la versión estable del prompt utilizada por el chatbot en producción. |

## Funcionamiento

La aplicación Java obtiene el contenido del prompt directamente desde GitHub mediante la API de GitHub.

- Al iniciar la aplicación, descarga el prompt correspondiente a la rama configurada.
- El contenido se mantiene en memoria para su utilización durante las conversaciones.
- Las actualizaciones se realizan automáticamente mediante webhooks de GitHub.
- Cada ambiente descarga únicamente el contenido de la rama que tiene configurada.

### Actualización automática

Cuando se realiza un `push` a una rama:

1. GitHub envía una notificación al webhook del ambiente correspondiente.
2. La aplicación Java valida la firma de seguridad del webhook.
3. Verifica que el repositorio y la rama coincidan con su configuración.
4. Descarga la versión actualizada del archivo `oltursa-ventas.md`.
5. Actualiza el prompt en memoria para las siguientes interacciones.

## Configuración

La aplicación utiliza las siguientes variables de entorno:

| Variable | Descripción |
|---|---|
| `GITHUB_TOKEN` | Token de acceso de GitHub con permisos de lectura al repositorio. |
| `GITHUB_REPO` | Repositorio de prompts. |
| `GITHUB_BRANCH` | Rama correspondiente al ambiente. |
| `GITHUB_PROMPT_FILE` | Archivo que contiene el prompt. |
| `GITHUB_WEBHOOK_SECRET` | Secreto utilizado para validar las notificaciones de GitHub. |

### Valores por ambiente

**Test**

```properties
GITHUB_REPO=organizacion/oltursa-prompts
GITHUB_BRANCH=pruebas
GITHUB_PROMPT_FILE=oltursa-ventas.md
```

**Producción**

```properties
GITHUB_REPO=organizacion/oltursa-prompts
GITHUB_BRANCH=main
GITHUB_PROMPT_FILE=oltursa-ventas.md
```

Los tokens y secretos deben configurarse mediante variables de entorno y nunca deben almacenarse en el repositorio.

## Flujo de publicación

1. Realizar los cambios del prompt en la rama `pruebas`.
2. Validar el comportamiento del chatbot en el ambiente Test.
3. Una vez aprobados los cambios, integrar la versión a `main`.
4. El webhook de producción notificará a la aplicación para actualizar el prompt.

## Consideraciones

- Mantener las ramas `pruebas` y `main` sincronizadas mediante cambios aprobados.
- No realizar modificaciones directamente en `main` sin validación previa.
- No almacenar credenciales, tokens ni secretos en los archivos del repositorio.
- Mantener el historial de cambios mediante commits para facilitar auditorías y reversiones.

---

**Oltursa – Chatbot de Ventas**

Administración centralizada y versionamiento de instrucciones del asistente virtual.
