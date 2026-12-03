# Hito 4 - Seguridad (`proyecto-equipo3`)

## Autenticacion y documentacion
- Variable `API_KEY` configurada en Render y validada mediante cabecera `x-api-key` (`401` sin cabecera, `403` con llave invalida, `200` con llave valida).
- Variable `MOSTRAR_DOCS=0` configurada en Render (`/docs` devuelve `404 Not Found`).

## Certificado TLS / HTTPS
- URL: https://proyecto-equipo3.onrender.com
- Emitido para: onrender.com
- Emisor: WE1 / Google Trust Services
- Vigencia: 19 de noviembre de 2026 al 17 de febrero de 2027

## Manejo de datos personales
- La aplicacion no almacena datos personales ni historiales clinicos de pacientes; unicamente recibe 30 valores numericos en memoria para clasificar el tumor y devuelve el resultado sin guardar nada en base de datos o archivos.
