# MOD6-LAB3: API de Pólizas Vehiculares en AWS con EC2, Docker y Security Groups

**Instructor:** Miguel Leyva

---

# 1. Objetivo y Alcance

## Objetivo

Desplegar una API REST containerizada en Node.js sobre una instancia EC2 pública, protegida por API Key, que registre y consulte pólizas vehiculares en una base de datos MySQL ejecutada en un segundo contenedor Docker sobre la misma instancia, comunicados mediante una red interna de Docker.

## Alcance

Al finalizar el laboratorio, el alumno habrá implementado:

- Una VPC con subred pública en AWS Academy.
- Un Internet Gateway y Route Table correctamente configurados.
- Un Security Group con reglas de mínimo privilegio.
- Una instancia EC2 con dos contenedores Docker: API Node.js y MySQL.
- Una red Docker interna que conecta los contenedores sin exponer MySQL a internet.
- Una API Express con middleware de autenticación por API Key.
- Pruebas desde Postman validando autenticación, registro y consulta de pólizas.
- Validación de que el puerto 3306 no es accesible desde internet.

---

# 2. Prerrequisitos y Herramientas

## Prerrequisitos funcionales

| Elemento | Detalle |
|---|---|
| Cuenta AWS | AWS Academy Learner Lab activo (us-east-1) |
| Par de claves EC2 | `vockey` (disponible por defecto en us-east-1) |
| Instance Profile | `LabInstanceProfile` (pre-creado en el lab) |
| Región | `us-east-1` obligatoria |

## Herramientas requeridas

| Herramienta | Uso |
|---|---|
| Consola web AWS | Crear y configurar todos los recursos |
| EC2 Instance Connect | Acceder a la instancia desde el navegador |
| Postman | Probar los endpoints de la API |

> No se requiere Docker local ni CLI instalada en tu máquina. Todo se ejecuta desde el navegador.

## Restricciones AWS Academy a tener en cuenta

| Restricción | Detalle |
|---|---|
| Región | Solo `us-east-1` o `us-west-2`. Este laboratorio usa `us-east-1` |
| Tipos de instancia | Se usará `t3.small` |
| IAM | No se pueden crear usuarios ni roles. Usar `LabRole` / `LabInstanceProfile` |
| IP pública | Cambia al reiniciar la instancia. Actualizar en Postman al inicio de cada sesión |
| Costo | Detener la instancia al finalizar la sesión para preservar créditos |

---

# 3. El Problema (AS-IS)

## Contexto

**Seguros Andinos** necesita un sistema básico para registrar pólizas vehiculares. El equipo de desarrollo construyó un prototipo rápido: una API Node.js sin autenticación y con MySQL accesible directamente desde internet en el puerto 3306.

La aplicación funciona, pero cualquier persona con la IP del servidor puede conectarse directamente a la base de datos o consumir la API sin ninguna credencial.

## Riesgos identificados

| Riesgo | Impacto |
|---|---|
| MySQL expuesto en puerto 3306 a internet | Cualquier atacante puede intentar conectarse directamente a la base de datos |
| API sin autenticación | Cualquier cliente puede registrar o consultar pólizas sin credenciales |
| Sin control de acceso por origen | Cualquier IP puede invocar cualquier endpoint |

## Arquitectura AS-IS

```mermaid
graph TB
    subgraph Internet
        CLIENTE[🖥️ Cliente / Atacante]
    end

    subgraph EC2["EC2 (IP pública)"]
        NODEJS["Node.js API\n(sin autenticación)"]
        MYSQL["MySQL\n(puerto 3306 expuesto)"]
        NODEJS --- MYSQL
    end

    CLIENTE -->|"HTTP sin autenticación"| NODEJS
    CLIENTE -->|"TCP 3306 directo ⚠️"| MYSQL
```

## Problema central

La base de datos no debería ser accesible desde internet bajo ninguna circunstancia, y la API debería requerir credenciales para operar. Una arquitectura mínimamente segura cierra el puerto 3306 al exterior y autentica a los consumidores de la API.

---

# 4. La Solución (TO-BE)

## Propuesta

Dos contenedores Docker en la misma instancia EC2, conectados por una **red interna de Docker**. El contenedor MySQL no expone su puerto hacia el exterior, solo es accesible desde dentro de la red Docker. La API implementa un middleware que valida el header `x-api-key` en cada solicitud.

## Decisiones de diseño

| Decisión | Justificación |
|---|---|
| Docker network interna | MySQL solo es accesible entre contenedores, no desde internet |
| Puerto 3306 no publicado al host | El Security Group no necesita abrir 3306; Docker lo bloquea por diseño |
| API Key en header `x-api-key` | Control de acceso simple y verificable desde Postman |
| Una sola instancia EC2 | Reduce complejidad de red para un laboratorio introductorio |
| `LabInstanceProfile` en la instancia | Permite acceso por EC2 Instance Connect sin gestionar claves SSH manualmente |

## Flujo esperado

1. El alumno envía `POST /polizas` desde Postman con el header `x-api-key`.
2. El middleware de la API valida la clave. Si es inválida, retorna `HTTP 401`.
3. Si la clave es válida, la API inserta el registro en MySQL via red Docker interna.
4. El alumno consulta `GET /polizas` y obtiene el listado de pólizas registradas.
5. Un intento de conexión al puerto 3306 desde internet resulta en timeout.

## Arquitectura TO-BE

```mermaid
graph TB
    subgraph Internet
        POSTMAN[🖥️ Postman / Cliente]
    end

    subgraph AWS["AWS Cloud — us-east-1"]
        subgraph VPC["VPC: 10.0.0.0/16"]
            subgraph PublicSubnet["Subred Pública — 10.0.1.0/24"]
                SG["🔒 Security Group\nTCP 3000 desde 0.0.0.0/0\nTCP 22 desde tu IP\n3306 ❌ cerrado a internet"]
                subgraph EC2["🖥️ EC2 t3.small — IP pública dinámica"]
                    subgraph DockerNet["🐳 Red Docker interna"]
                        API["Contenedor API\nNode.js :3000"]
                        DB["Contenedor MySQL\n:3306 solo interno"]
                        API -->|"mysql://db:3306"| DB
                    end
                end
                SG --> EC2
            end
            IGW["🌐 Internet Gateway"]
        end
    end

    POSTMAN -->|"HTTP :3000\nx-api-key: header"| IGW
    IGW --> API
```

## Resultado de seguridad esperado

- MySQL no tiene puerto expuesto al host ni a internet.
- El Security Group no requiere abrir el puerto 3306.
- La API rechaza solicitudes sin `x-api-key` válido con HTTP 401.
- Un atacante externo obtiene timeout al intentar conectarse al puerto 3306.

---

# 5. Laboratorio Guiado

## Fase 1. Crear la VPC y componentes de red

### Paso 1.1 — Crear la VPC

1. En la consola AWS ir a **VPC → Your VPCs → Create VPC**.
2. Seleccionar **VPC only**.
3. Configurar:

| Campo | Valor |
|---|---|
| Name tag | `vpc-seguros-lab` |
| IPv4 CIDR | `10.0.0.0/16` |
| Tenancy | Default |

4. Clic en **Create VPC**.

### Paso 1.2 — Crear la subred pública

1. Ir a **VPC → Subnets → Create subnet**.
2. Seleccionar `vpc-seguros-lab`.
3. Configurar:

| Campo | Valor |
|---|---|
| Subnet name | `subnet-publica-lab` |
| Availability Zone | `us-east-1a` |
| IPv4 CIDR | `10.0.1.0/24` |

4. Clic en **Create subnet**.
5. Seleccionar la subred creada → **Actions → Edit subnet settings**.
6. Marcar **Enable auto-assign public IPv4 address** → Guardar.

> 💡 Este paso es crítico. Sin él, la instancia EC2 no recibirá IP pública automáticamente.

### Paso 1.3 — Crear y adjuntar el Internet Gateway

1. Ir a **VPC → Internet Gateways → Create internet gateway**.
2. Nombre: `igw-seguros-lab`.
3. Clic en **Create internet gateway**.
4. **Actions → Attach to VPC → vpc-seguros-lab → Attach**.

### Paso 1.4 — Configurar la Route Table pública

1. Ir a **VPC → Route Tables**.
2. Seleccionar la route table de `vpc-seguros-lab`. Renombrarla `rt-publica-lab`.
3. Pestaña **Routes → Edit routes → Add route**:

| Destination | Target |
|---|---|
| `0.0.0.0/0` | `igw-seguros-lab` |

4. Guardar cambios.
5. Pestaña **Subnet associations → Edit subnet associations**.
6. Seleccionar `subnet-publica-lab` → Guardar.

---

## Fase 2. Crear el Security Group

1. Ir a **EC2 → Security Groups → Create security group**.
2. Configurar:

| Campo | Valor |
|---|---|
| Security group name | `sg-app-lab` |
| Description | `Permite trafico HTTP al servidor de la API` |
| VPC | `vpc-seguros-lab` |

3. **Inbound rules → Add rule**:

| Type | Protocol | Port | Source | Descripción |
|---|---|---|---|---|
| Custom TCP | TCP | 3000 | `0.0.0.0/0` | API Node.js |
| SSH | TCP | 22 | `0.0.0.0/0` | EC2 Instance Connect |

4. Dejar **Outbound rules** con la regla por defecto (`All traffic`).
5. Clic en **Create security group**.

> 💡 El puerto 3306 no aparece en las reglas inbound. MySQL solo vive dentro de la red Docker interna y nunca recibe tráfico desde internet.

---

## Fase 3. Lanzar la instancia EC2

### Paso 3.1 — Crear la instancia

1. Ir a **EC2 → Instances → Launch instances**.
2. Configurar:

| Campo | Valor |
|---|---|
| Name | `ec2-lab` |
| AMI | Amazon Linux 2023 AMI |
| Instance type | `t3.small` |
| Key pair | `vockey` |

3. En **Network settings → Edit**:

| Campo | Valor |
|---|---|
| VPC | `vpc-seguros-lab` |
| Subnet | `subnet-publica-lab` |
| Auto-assign public IP | Enable |
| Security group | `sg-app-lab` |

4. En **Advanced details → IAM instance profile**: seleccionar `LabInstanceProfile`.
5. Clic en **Launch instance**.

### Paso 3.2 — Conectarse a la instancia

1. Ir a **EC2 → Instances → ec2-lab**.
2. Clic en **Connect → EC2 Instance Connect → Connect**.

Se abre una terminal en el navegador.

---

## Fase 4. Instalar Docker y preparar el entorno

### Paso 4.1 — Instalar Docker

```bash
sudo yum update -y
sudo yum install -y docker
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
```

Cerrar la sesión y reconectarse por EC2 Instance Connect para aplicar el grupo:

```bash
exit
```

Reconectarse y verificar:

```bash
docker --version
```

### Paso 4.2 — Crear la red Docker interna

```bash
docker network create red-seguros
```

> 💡 Esta red permite que los contenedores se comuniquen entre sí usando sus nombres como hostname, sin exponer puertos al exterior.

---

## Fase 5. Levantar el contenedor MySQL

```bash
docker volume create mysql-data

docker run -d \
  --name db \
  --network red-seguros \
  --restart unless-stopped \
  -e MYSQL_ROOT_PASSWORD=Lab2026Secure! \
  -e MYSQL_DATABASE=seguros_db \
  -e MYSQL_USER=api_user \
  -e MYSQL_PASSWORD=DBPASS2026! \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

> 💡 Nota que **no se usa `-p 3306:3306`**. El puerto MySQL no se publica al host, solo es accesible dentro de `red-seguros`.

Verificar que está corriendo:

```bash
docker ps
```

Esperar 30 segundos e inicializar la base de datos:

```bash
docker exec -it db mysql -u api_user -pDBPASS2026! seguros_db -e "
CREATE TABLE polizas_vehiculares (
  id             INT AUTO_INCREMENT PRIMARY KEY,
  numero_poliza  VARCHAR(20)   NOT NULL UNIQUE,
  placa          VARCHAR(10)   NOT NULL,
  propietario    VARCHAR(100)  NOT NULL,
  marca          VARCHAR(50)   NOT NULL,
  anio           INT           NOT NULL,
  tipo_cobertura ENUM('BASICA','COMPLETA','PREMIUM') NOT NULL DEFAULT 'BASICA',
  prima_mensual  DECIMAL(10,2) NOT NULL,
  fecha_inicio   DATE          NOT NULL,
  estado         ENUM('ACTIVA','SUSPENDIDA','VENCIDA') NOT NULL DEFAULT 'ACTIVA',
  creado_en      TIMESTAMP     DEFAULT CURRENT_TIMESTAMP
);"
```

Verificar la tabla:

```bash
docker exec -it db mysql -u api_user -pDBPASS2026! seguros_db -e "DESCRIBE polizas_vehiculares;"
```

---

## Fase 6. Crear y levantar el contenedor de la API

### Paso 6.1 — Crear los archivos de la aplicación

```bash
mkdir -p ~/api-seguros/src
cd ~/api-seguros
```

Crear `package.json`:

```bash
cat > package.json << 'EOF'
{
  "name": "api-seguros",
  "version": "1.0.0",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mysql2": "^3.6.0"
  }
}
EOF
```

Crear `src/app.js`:

```bash
cat > src/app.js << 'EOF'
const express = require('express');
const mysql   = require('mysql2/promise');

const app  = express();
const PORT = 3000;

const API_KEY = process.env.API_KEY || 'clave-secreta-lab-2026';
const DB_HOST = process.env.DB_HOST || 'db';
const DB_USER = process.env.DB_USER || 'api_user';
const DB_PASS = process.env.DB_PASS || 'DBPASS2026!';
const DB_NAME = process.env.DB_NAME || 'seguros_db';

const pool = mysql.createPool({
  host:            DB_HOST,
  user:            DB_USER,
  password:        DB_PASS,
  database:        DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
});

app.use(express.json());

function autenticar(req, res, next) {
  const clave = req.headers['x-api-key'];
  if (!clave || clave !== API_KEY) {
    return res.status(401).json({ error: 'API Key invalida o ausente' });
  }
  next();
}

app.get('/health', async (req, res) => {
  try {
    const conn = await pool.getConnection();
    conn.release();
    res.json({ status: 'ok', bd: 'conectada' });
  } catch {
    res.status(503).json({ status: 'error', bd: 'sin conexion' });
  }
});

app.post('/polizas', autenticar, async (req, res) => {
  const { numero_poliza, placa, propietario, marca, anio,
          tipo_cobertura, prima_mensual, fecha_inicio } = req.body;

  if (!numero_poliza || !placa || !propietario || !marca ||
      !anio || !prima_mensual || !fecha_inicio) {
    return res.status(400).json({ error: 'Faltan campos obligatorios' });
  }

  try {
    const [result] = await pool.execute(
      `INSERT INTO polizas_vehiculares
         (numero_poliza, placa, propietario, marca, anio,
          tipo_cobertura, prima_mensual, fecha_inicio)
       VALUES (?, ?, ?, ?, ?, ?, ?, ?)`,
      [numero_poliza, placa, propietario, marca, anio,
       tipo_cobertura || 'BASICA', prima_mensual, fecha_inicio]
    );
    res.status(201).json({ mensaje: 'Poliza registrada', id: result.insertId });
  } catch (err) {
    if (err.code === 'ER_DUP_ENTRY') {
      return res.status(409).json({ error: 'El numero de poliza ya existe' });
    }
    res.status(500).json({ error: 'Error interno', detalle: err.message });
  }
});

app.get('/polizas', autenticar, async (req, res) => {
  try {
    const [rows] = await pool.execute(
      'SELECT * FROM polizas_vehiculares ORDER BY creado_en DESC'
    );
    res.json({ total: rows.length, polizas: rows });
  } catch (err) {
    res.status(500).json({ error: 'Error interno', detalle: err.message });
  }
});

app.listen(PORT, () => {
  console.log(`API Seguros escuchando en puerto ${PORT}`);
  console.log(`BD Host: ${DB_HOST}`);
});
EOF
```

Crear `Dockerfile`:

```bash
cat > Dockerfile << 'EOF'
FROM node:18-alpine
WORKDIR /app
COPY package.json .
RUN npm install --omit=dev
COPY src/ ./src/
EXPOSE 3000
CMD ["node", "src/app.js"]
EOF
```

### Paso 6.2 — Construir y ejecutar el contenedor de la API

```bash
cd ~/api-seguros

docker build -t api-seguros:1.0.0 .

docker run -d \
  --name api \
  --network red-seguros \
  --restart unless-stopped \
  -p 3000:3000 \
  -e API_KEY="clave-secreta-lab-2026" \
  -e DB_HOST="db" \
  -e DB_USER="api_user" \
  -e DB_PASS="DBPASS2026!" \
  -e DB_NAME="seguros_db" \
  api-seguros:1.0.0
```

### Paso 6.3 — Verificar que ambos contenedores están corriendo

```bash
docker ps
```

Deben aparecer dos contenedores: `api` y `db`, ambos con estado `Up`.

### Paso 6.4 — Verificar logs de la API

```bash
docker logs api
```

Debe mostrar:
```
API Seguros escuchando en puerto 3000
BD Host: db
```

### Paso 6.5 — Obtener la IP pública de la instancia

1. Ir a **EC2 → Instances → ec2-lab**.
2. Copiar el valor de **Public IPv4 address** (ejemplo: `54.210.33.12`).
3. Usar esta IP en Postman.

> ⚠️ Esta IP cambia si la instancia se detiene y reinicia. Actualizarla en Postman al comenzar cada sesión.

---

# 6. Pruebas desde Postman

## Configuración inicial

Crear una nueva colección `MOD6-LAB3` con variables:

| Variable | Valor |
|---|---|
| `base_url` | `http://<IP_PUBLICA_EC2>:3000` |
| `api_key` | `clave-secreta-lab-2026` |

---

## Escenario A — Health check

| Campo | Valor |
|---|---|
| Método | `GET` |
| URL | `{{base_url}}/health` |

**Resultado esperado — HTTP 200:**
```json
{
  "status": "ok",
  "bd": "conectada"
}
```

---

## Escenario B — Registrar póliza con API Key válida

| Campo | Valor |
|---|---|
| Método | `POST` |
| URL | `{{base_url}}/polizas` |
| Header | `x-api-key: {{api_key}}` |
| Header | `Content-Type: application/json` |

**Body:**
```json
{
  "numero_poliza": "POL-2024-001",
  "placa": "ABC-123",
  "propietario": "Juan Perez Garcia",
  "marca": "Toyota",
  "anio": 2022,
  "tipo_cobertura": "COMPLETA",
  "prima_mensual": 185.50,
  "fecha_inicio": "2024-01-15"
}
```

**Resultado esperado — HTTP 201:**
```json
{
  "mensaje": "Poliza registrada",
  "id": 1
}
```

---

## Escenario C — Consultar pólizas

| Campo | Valor |
|---|---|
| Método | `GET` |
| URL | `{{base_url}}/polizas` |
| Header | `x-api-key: {{api_key}}` |

**Resultado esperado — HTTP 200:**
```json
{
  "total": 1,
  "polizas": [...]
}
```

---

## Escenario D — API Key inválida

Mismo request que Escenario B pero con:
```
x-api-key: clave-incorrecta
```

**Resultado esperado — HTTP 401:**
```json
{
  "error": "API Key invalida o ausente"
}
```

---

## Escenario E — Sin API Key

Mismo request que Escenario B pero **sin el header `x-api-key`**.

**Resultado esperado — HTTP 401:**
```json
{
  "error": "API Key invalida o ausente"
}
```

---

# 7. Ejercicio Propuesto: Validar el Aislamiento del Puerto MySQL

## Contexto

Aunque MySQL y la API están en la misma instancia, el puerto 3306 no debe ser accesible desde internet. El objetivo es verificarlo empíricamente.

## Actividad 1 — Confirmar que el puerto 3306 no responde desde internet

Desde **AWS CloudShell** (no desde la instancia), ejecutar:

```bash
nc -zv <IP_PUBLICA_EC2> 3306
```

> 💡 **Pista:** El resultado esperado es `Connection refused` o timeout. Compáralo con el resultado del mismo comando en el puerto 3000, que sí debe responder.

## Actividad 2 — Confirmar que los contenedores se ven entre sí

Desde la terminal de la instancia EC2:

```bash
docker exec -it api ping db -c 3
```

> 💡 **Pista:** Si ves respuestas del ping, confirma que la red Docker interna `red-seguros` está funcionando correctamente y que `db` es el hostname del contenedor MySQL.

## Actividad 3 — Registrar una segunda póliza y verificar en MySQL

1. Registrar `POL-2024-002` vía Postman.
2. Consultar `GET /polizas` y verificar que aparecen ambas pólizas.
3. Verificar directamente en MySQL:

```bash
docker exec -it db mysql -u api_user -pDBPASS2026! seguros_db \
  -e "SELECT numero_poliza, placa, propietario, tipo_cobertura FROM polizas_vehiculares;"
```

> 💡 **Pista:** Los datos que ves en MySQL deben coincidir exactamente con los que retorna la API en `GET /polizas`.

---

# 8. Limpieza de Recursos

> ⚠️ Detener o terminar recursos al finalizar para preservar créditos AWS Academy.

## Opción A — Detener (para continuar en otra sesión)

1. Ir a **EC2 → Instances → ec2-lab**.
2. **Actions → Instance State → Stop**.

> ⚠️ Al reiniciar la instancia, la IP pública cambiará. Actualizar en Postman.

## Opción B — Terminar (lab completado)

1. Ir a **EC2 → Instances → ec2-lab**.
2. **Actions → Instance State → Terminate**.
3. Eliminar en orden:
   - **EC2 → Security Groups → sg-app-lab**
   - **VPC → Internet Gateways**: desadjuntar `igw-seguros-lab` y eliminar
   - **VPC → Subnets**: eliminar `subnet-publica-lab`
   - **VPC → Your VPCs**: eliminar `vpc-seguros-lab`

## Resumen de recursos del laboratorio

| Recurso | Nombre |
|---|---|
| VPC | `vpc-seguros-lab` |
| Subred pública | `subnet-publica-lab` |
| Internet Gateway | `igw-seguros-lab` |
| Route Table | `rt-publica-lab` |
| Security Group | `sg-app-lab` |
| EC2 | `ec2-lab` |
| Contenedor API | `api` |
| Contenedor BD | `db` |
| Red Docker | `red-seguros` |
| Volumen Docker | `mysql-data` |
