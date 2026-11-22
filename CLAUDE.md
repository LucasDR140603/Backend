# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Backend Express 5 + Socket.IO + PostgreSQL para una app de registro de horas/gastos (clientes → centros → proyectos → registros de usuarios). Proyecto TypeScript ESM que Node ejecuta directamente (type stripping), sin build, sin linter y sin tests (`npm test` solo falla a propósito). El código, los nombres y los mensajes de error están en español.

## Comandos

- Arrancar en local: `node .` (entrada `index.ts`, puerto `process.env.port` en minúsculas o `8081`). Necesita Node 22.18+ y Postgres. Hay que lanzarlo desde la raíz, porque las rutas de `uploads/` son relativas al cwd.
- Comprobar tipos: `node_modules/.bin/tsc --noEmit` (no hay script de npm y Node no comprueba tipos al ejecutar; requiere `npm install`).
- Para que las cookies funcionen sobre HTTP en local hay que poner `NODE_ENV=development` (si no, se emiten con `secure:true`).
- Docker: `docker build -t backend .` y luego el comando de `docker.txt` (mapea `8080:8081`, usa `DB_HOST=host.docker.internal` y `--env-file .env`).
- `docker.txt` no monta volumen para `uploads/`: las fotos subidas se pierden al recrear el contenedor.
- Probar endpoints a mano: `.request.rest` (no versionado; extensión REST Client). Usa `8081` para local y `8080` para el contenedor.

## Configuración (`.env`)

`JWT_SECRET`, `JWT_SECRET_REFRESH`, `PASSWORD` (Postgres), `REGISTER_KEY`, `EMAIL_PASS`, `TURNSTILE_SECRET`, `DB_HOST` (opcional, por defecto `localhost`). La BD es fija: usuario `postgres`, base `grp`, puerto 5432 (`conexion.ts`). A `PASSWORD` y `EMAIL_PASS` se les quitan las comillas simples con `replaceAll`.

## TypeScript

- Los imports relativos llevan la extensión `.ts`.
- Los imports solo de tipos llevan `type` (`verbatimModuleSyntax`).
- Solo vale sintaxis borrable (`erasableSyntaxOnly`): nada de `enum`, namespaces con código ni parameter properties.
- `req.user` y `socket.user` se declaran en `types/`.

## Arquitectura

- **`index.ts`**: monta todo bajo el prefijo `/webapi/`. Define directamente los endpoints públicos/de auth (`register`, `login`, `usuario`, `refresh`, `gmail`, `recuperar`, `comprobar`, `cambiarclave`, `logout`), el servido estático de `uploads/perfiles` y los routers de `routes/`. Los limitadores de `express-rate-limit` (global y estricto) solo cuentan peticiones fallidas, salvo `gmail`, que cuenta siempre en el estricto (contador compartido entre todos sus endpoints).
- **Routers (`routes/*.ts`, con mayúscula inicial; importa en Docker/Linux)**: se montan con middleware en `index.ts`:
  - `clientes`, `centros`, `proyectos` → `authenticate, admin` (`admin` deja pasar los GET a cualquiera, pero exige administrador para el resto de métodos).
  - `registros`, `usuarios` → solo `authenticate`; los permisos van en cada handler:
    - Lectura: el admin lo ve todo y el resto solo lo suyo.
    - Escritura de `registros`: solo el dueño, **tampoco un admin** puede tocar los ajenos.
    - `PUT /usuarios`: sobre otro usuario, un admin solo cambia `administrador` y `operativo`; sobre uno mismo, esos dos campos no se pueden cambiar.
    - `DELETE /usuarios/:id`: solo un admin, y nunca a sí mismo.
- **Autenticación (`funciones.ts`)**: `jwtear()` firma un access token de 15 min y un refresh de 7 días, con payload `{id}`. `authenticate` acepta la cookie `token` o `Authorization: Bearer`, y en cada petición vuelve a leer `id, administrador` de la BD (solo usuarios con `operativo=true`). Los clientes de navegador (los que mandan cabecera `Origin`) reciben los tokens como cookies httpOnly; los demás los reciben en el JSON. La recuperación de contraseña usa JWT de un solo propósito (`authenticate_email`) que llevan un HMAC del código enviado por email.
- **Tiempo real (`conexion.ts` + `socket.ts`)**: un `pg.Client` aparte hace `LISTEN cambios`. Los triggers de la BD (no están en este repo) publican `{tabla, operacion, datos}` y el listener reenvía el evento por Socket.IO como `"<operacion>-<tabla>"` (por ejemplo `insert-registros`). Salas: cada socket entra en la sala de su `user.id` y los admins además en `administradores`. `clientes`, `centros` y `proyectos` se emiten a todos los sockets. Los cambios de `registros`/`usuarios` solo van a los admins y al usuario afectado; los cambios de `usuarios` también mueven sockets dentro o fuera de `administradores`. Socket.IO va en la ruta `/webapi/socket.io`, solo con transporte websocket.
- **Esquema**: no hay SQL de esquema ni migraciones en el repo. Los `insert into <tabla> values(...)` de `clientes`, `centros` y `registros` dependen del orden de las columnas. La consulta `ccpu` está copiada en `Proyectos.ts`, `Registros.ts` y `Usuarios.ts`: los cambios de columnas van en todas las copias.
- **Fechas**: `adaptar()` reformatea las columnas `inicio`/`fin` a `YYYY-MM-DDTHH:mm` (hora local) antes de responder; los endpoints `.../ccpu` formatean en SQL con `to_char`. El tipo `numeric` (OID 1700) se convierte a float de forma global.
- **Convención de rutas**: el sufijo `/abierto-cerrado` devuelve también los elementos cerrados (`clientes`/`centros` con `abierto=false`, `proyectos.fin` no nulo, usuarios no operativos); la versión sin sufijo filtra solo los abiertos/activos, excepto `proyectos/:id/registros[/ccpu]` y `usuarios/:id/:id_proyecto/registros/ccpu`, que no filtran. `ccpu` = respuesta con joins a cliente, centro, proyecto y usuario.
- **Reglas de contraseña**: `comprobarClave()` (8 o más caracteres, mayúsculas y minúsculas, dígito, símbolo, sin espacios) solo se llama en `register` y `PUT /usuarios/:campo`; **no** en `cambiarclave` ni en `PUT /usuarios`. Los cuatro rechazan una clave que ya use otro usuario (bcrypt contra todas). El primer usuario que se registra queda como administrador.
- Las fotos de perfil se suben con multer a `uploads/perfiles/` y se sirven en `/webapi/perfiles/<archivo>`.

## Notas

- Los orígenes CORS están repetidos en `index.ts` y `socket.ts`; hay que mantenerlos sincronizados.
- `node_modules/` está versionado solo en parte: figura en `.gitignore`, pero los paquetes añadidos antes siguen en git (las devDependencies no). Instalar o actualizar paquetes puede ensuciar el diff.
