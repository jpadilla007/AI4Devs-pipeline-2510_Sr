# Prompts utilizados para generar el pipeline (GitHub Actions)

Este documento recoge los prompts o instrucciones equivalentes que se han utilizado para generar cada parte del pipeline definido en `.github/workflows/pipeline.yml`.

---

## 1. Tests de backend

**Prompt:**

> Crea un job de GitHub Actions que ejecute los tests del backend. El backend es una aplicación Node.js/TypeScript en la carpeta `backend/`. Usa Node 20, instala dependencias con `npm ci` (usando el cache de npm con `package-lock.json` del backend), ejecuta `npx prisma generate` y luego `npm test` (Jest). El job debe ejecutarse en `ubuntu-latest` y el working-directory por defecto debe ser `backend/`. No se requiere base de datos en CI porque los tests hacen mock de Prisma.

**Resultado:** Job `test-backend` que hace checkout, setup-node con cache, `npm ci`, `prisma generate` y `npm test` en el directorio `backend/`.

---

## 2. Generación del build del backend

**Prompt:**

> Crea un job de GitHub Actions que genere el build del backend. Depende del job de tests (`test-backend`). En el directorio `backend/` ejecuta: instalación de dependencias con `npm ci`, `npx prisma generate` y `npm run build` (TypeScript compila a `dist/`). Después, sube un artifact con el contenido necesario para desplegar: la carpeta `dist/`, `package.json`, `package-lock.json` y la carpeta `prisma/` (para migraciones y schema). El artifact debe llamarse `backend-build` para usarlo en el paso de despliegue.

**Resultado:** Job `build-backend` con `needs: test-backend`, mismos pasos de instalación y Prisma, más `npm run build` y `actions/upload-artifact` con los paths indicados.

---

## 3. Despliegue del backend en EC2

**Prompt:**

> Crea un job de GitHub Actions que despliegue el backend en una instancia EC2. El job depende del job de build (`build-backend`). Descarga el artifact `backend-build`, configura el SSH usando el secret `EC2_SSH_KEY` (clave privada PEM) con `webfactory/ssh-agent`, añade el host EC2 a `known_hosts` usando el secret `EC2_INSTANCE` (IP o DNS). Copia al EC2 vía SCP la carpeta `dist`, `package.json`, `package-lock.json` y `prisma` al directorio de la aplicación en el servidor (usar variable/secret para usuario y ruta, por defecto usuario `ec2-user` y ruta `/home/ec2-user/app`). Por SSH, en ese directorio ejecuta: `npm ci --omit=dev`, `npx prisma generate`, y luego reinicia la app con PM2 (`pm2 restart backend` o si no existe `pm2 start dist/index.js --name backend`) y `pm2 save`. Usar secretos para `EC2_INSTANCE` y `EC2_SSH_KEY`; usuario y ruta pueden ser variables de repositorio con valores por defecto.

**Resultado:** Job `deploy-ec2` que descarga el artifact, configura SSH, hace SCP de los archivos y ejecuta por SSH la instalación de dependencias, Prisma generate y reinicio con PM2, usando `EC2_USER` y `EC2_APP_PATH` con valores por defecto.

---

## Trigger del pipeline

**Prompt:**

> El pipeline debe dispararse con un push a una rama que tenga un Pull Request abierto. Solo ejecutar cuando cambien archivos del backend o del propio workflow.

**Resultado:** `on: pull_request` con `types: [opened, synchronize, reopened]`, `branches: [main]` y `paths` filtrando `backend/**` y `.github/workflows/pipeline.yml`.


.