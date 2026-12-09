# task-system-ashlyn

## Integración automática de GitHub Actions con Jira

Este proyecto implementa un pipeline de automatización
que conecta GitHub Actions con Jira mediante su API REST.

## Funcionamiento

El pipeline se ejecuta automáticamente al realizar un push.

Cuando detecta una clave de Jira en el nombre de la rama
o en el mensaje del commit:

- Identifica el ticket correspondiente.
- Publica un comentario con el autor, la rama, el mensaje
  y el enlace del commit.
- Cambia el estado del ticket a Code Review.
- Asigna automáticamente el campo Code Reviewer.

Si no encuentra una clave de Jira, finaliza correctamente
sin modificar ningún ticket.

## Secrets necesarios

- JIRA_API_TOKEN
- JIRA_BASE_URL
- JIRA_EMAIL
- JIRA_FIELD_ID
- JIRA_REVIEWER_ID

## Seguridad

Las credenciales se almacenan en GitHub Actions Secrets.
Ningún token ni contraseña se encuentra en el código fuente.

## Pruebas realizadas

- Rama con clave: feature/TSA-1-validacion.
- Rama sin clave: feature/prueba-sin-clave.

## Tecnologías utilizadas

- Git
- GitHub
- GitHub Actions
- Jira
- API REST
- Python
- YAML
