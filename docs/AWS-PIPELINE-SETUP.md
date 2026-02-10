# Configuración AWS y GitHub para el pipeline

Guía para dejar listo AWS y GitHub Actions para el pipeline definido en `.github/workflows/pipeline.yml` (tests → build → deploy a EC2).

---

## 1. Qué debes configurar en AWS

### 1.1 Instancia EC2

- **AMI:** Amazon Linux 2 o Ubuntu.
- **Tipo:** por ejemplo `t2.micro` para pruebas.
- **Par de claves:** crea o selecciona un par de claves (.pem) y guárdalo; lo usarás como `EC2_SSH_KEY` en GitHub.

### 1.2 Grupo de seguridad (Security Group)

En la instancia, permite tráfico entrante en:

| Puerto | Origen        | Uso              |
|--------|---------------|------------------|
| 22     | 0.0.0.0/0 *   | SSH (GitHub → EC2) |
| 3010   | 0.0.0.0/0 *   | Backend (Express)  |

\* En producción restringe el origen (por ejemplo IPs de GitHub).

### 1.3 Dentro de la instancia EC2 (por SSH)

1. **Node.js (v20 recomendado):**
   - Amazon Linux 2:
     ```bash
     curl -sL https://rpm.nodesource.com/setup_20.x | sudo bash -
     sudo yum install -y nodejs
     ```
   - Ubuntu:
     ```bash
     curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
     sudo apt-get install -y nodejs
     ```

2. **PM2 (gestión del proceso):**
   ```bash
   sudo npm install -g pm2
   ```

3. **Directorio de la aplicación** (debe existir antes del primer deploy):
   ```bash
   sudo mkdir -p /home/ec2-user/app
   sudo chown ec2-user:ec2-user /home/ec2-user/app
   ```
   Si usas otro usuario (p. ej. `ubuntu`), crea la ruta en su home y úsala en la variable `EC2_APP_PATH`.

4. **Variables de entorno / .env:**  
   Crea en `/home/ec2-user/app` (o tu `EC2_APP_PATH`) un `.env` con al menos:
   ```env
   DATABASE_URL=postgresql://usuario:password@host:5432/base_de_datos
   ```
   O configura las variables que use tu backend. El pipeline no sube `.env`; debe estar ya en el servidor.

5. **Base de datos:**  
   Si el backend usa PostgreSQL, instálalo en la instancia o usa RDS y pon la `DATABASE_URL` en el `.env`. Ejecuta migraciones cuando sea necesario (manual o en un script post-deploy).

---

## 2. Qué debes configurar en GitHub

### 2.1 Secretos del repositorio (Settings → Secrets and variables → Actions → Secrets)

| Secreto        | Descripción |
|----------------|-------------|
| `EC2_INSTANCE` | IP pública o DNS de la instancia EC2 (ej: `3.12.34.56` o `ec2-3-12-34-56.compute-1.amazonaws.com`). |
| `EC2_SSH_KEY`  | Contenido completo del archivo `.pem` (clave privada) del par de claves usado al crear la EC2. Copia todo, incluyendo `-----BEGIN ... KEY-----` y `-----END ... KEY-----`. |

### 2.2 Variables del repositorio (opcional, con valores por defecto)

En **Settings → Secrets and variables → Actions → Variables** puedes definir:

| Variable       | Valor por defecto      | Cuándo usarla |
|----------------|------------------------|----------------|
| `EC2_USER`     | `ec2-user`             | Si en la AMI el usuario es otro (p. ej. Ubuntu: `ubuntu`). |
| `EC2_APP_PATH` | `/home/ec2-user/app`   | Si desplegamos en otra ruta (p. ej. `/home/ubuntu/app`). |

Si no las creas, el workflow usa esos valores por defecto.

---

## 3. Resumen rápido

1. **AWS:** EC2 con Security Group (22, 3010), Node.js, PM2, directorio de app creado, `.env` (y DB si aplica).
2. **GitHub:** Secretos `EC2_INSTANCE` y `EC2_SSH_KEY`; opcionalmente variables `EC2_USER` y `EC2_APP_PATH`.
3. **Trigger:** El pipeline se ejecuta en cada push a una rama que tenga un Pull Request abierto hacia `main` (y solo si cambian `backend/**` o el workflow).

Para más detalle sobre EC2 y buenas prácticas, ver la sección **Configuración de EC2 y GitHub Actions** en el [README principal](../README.md).
