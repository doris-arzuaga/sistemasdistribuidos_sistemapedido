# Sistema de Gestión de Pedidos Distribuido

Sistema distribuido para la gestión de pedidos con tolerancia a fallos y replicación de datos entre múltiples nodos.

---

## Descripción

Sistema de gestión de pedidos que permite administrar clientes, productos y pedidos con sincronización automática entre servidores distribuidos.

**Características principales:**
- CRUD completo de Clientes, Productos y Pedidos
- Sistema distribuido con múltiples nodos
- Replicación automática de datos
- Tolerancia a fallos
- Monitoreo de estado de nodos
- Interfaz web responsive

---

## Tecnologías Utilizadas

**Backend:**
- Python 3.8+
- Flask 2.3.0
- Flask-CORS 4.0.0
- MySQL 8.0+
- PyMySQL 1.1.0
- Apache Derby (logs de replicación)
- JPype1 1.4.1

**Frontend:**
- Angular 17.3.0
- TypeScript 5.4.0
- Bootstrap 5.3.0
- Font Awesome 6.5.0
- RxJS 7.8.0

---

## Requisitos Previos

### Software necesario (Windows 10/11):

1. **Python 3.8 o superior**
   - Descargar de: https://www.python.org/downloads/
   - Durante la instalación: marcar "Add Python to PATH"

2. **MySQL 8.0 o superior**
   - Descargar de: https://dev.mysql.com/downloads/installer/
   - Instalar MySQL Server y MySQL Workbench
   - Anotar la contraseña del usuario root

3. **Java JDK 8 o superior**
   - Descargar de: https://www.oracle.com/java/technologies/downloads/
   - Necesario para Apache Derby

4. **Node.js 18 o superior**
   - Descargar de: https://nodejs.org/
   - Incluye npm automáticamente

5. **Git for Windows** (opcional)
   - Descargar de: https://git-scm.com/download/win

### Verificar instalaciones:

Abrir CMD o PowerShell y ejecutar:

```cmd
python --version
pip --version
mysql --version
java -version
node --version
npm --version
```

---

## Instalación

### 1. Descargar el proyecto

**Opción A: Con Git**
```cmd
git clone https://github.com/tu-usuario/sistemasdistribuidos_sistemapedido.git
cd sistemasdistribuidos_sistemapedido
```

**Opción B: Descarga directa**
- Descargar el ZIP del repositorio
- Extraer en una carpeta
- Abrir CMD en esa carpeta

---

### 2. Configurar Backend

#### Paso 1: Ir a la carpeta del backend
```cmd
cd backend_sistema_pedidos
```

#### Paso 2: Crear entorno virtual
```cmd
python -m venv venv
```

#### Paso 3: Activar entorno virtual
```cmd
venv\Scripts\activate
```

**Nota:** Debe aparecer (venv) al inicio de la línea de comandos

#### Paso 4: Instalar dependencias

Crear archivo `requirements.txt` con este contenido:

```
Flask==2.3.0
Flask-CORS==4.0.0
PyMySQL==1.1.0
cryptography==41.0.0
JPype1==1.4.1
```

Luego instalar:
```cmd
pip install -r requirements.txt
```

#### Paso 5: Configurar MySQL

**Abrir MySQL Workbench o MySQL Command Line Client**

Ejecutar estos comandos:

```sql
-- Crear base de datos
CREATE DATABASE sistema_pedidos CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Usar la base de datos
USE sistema_pedidos;

-- Copiar y ejecutar el contenido completo del archivo sistema_pedidos.sql
```

**Alternativa desde CMD:**
```cmd
mysql -u root -p sistema_pedidos < sistema_pedidos.sql
```

#### Paso 6: Configurar conexión a MySQL

En el archivo de configuración del backend (config.py o app.py), verificar:

```python
MYSQL_CONFIG = {
    'host': 'localhost',
    'port': 3306,
    'user': 'root',
    'password': 'TU_PASSWORD_MYSQL',
    'database': 'sistema_pedidos'
}
```

Reemplazar `TU_PASSWORD_MYSQL` con la contraseña que configuraste en MySQL.

---

### 3. Configurar Frontend

#### Paso 1: Ir a la carpeta del frontend

Abrir una nueva ventana de CMD y navegar:

```cmd
cd frontend_sistema_pedidos
```

#### Paso 2: Instalar Angular CLI
```cmd
npm install -g @angular/cli@17
```

#### Paso 3: Verificar instalación
```cmd
ng version
```

#### Paso 4: Instalar dependencias
```cmd
npm install
```

Este proceso puede tardar varios minutos.

---

## Ejecución del Sistema

### Paso 1: Iniciar MySQL

Verificar que MySQL esté corriendo:

1. Presionar `Win + R`
2. Escribir `services.msc`
3. Buscar "MySQL80"
4. Si no está iniciado, clic derecho > Iniciar

---

### Paso 2: Iniciar Backend

Abrir CMD en la carpeta `backend_sistema_pedidos`:

```cmd
cd backend_sistema_pedidos
venv\Scripts\activate
python app.py
```

O especificando puerto y nodo:
```cmd
python app.py --nodo nodo1 --puerto 5000
```

**Salida esperada:**
```
 * Running on http://127.0.0.1:5000
 * Nodo: nodo1
 * Sistema de Pedidos Distribuido iniciado
```

**Dejar esta ventana abierta.**

---

### Paso 3: Iniciar Frontend

Abrir una NUEVA ventana de CMD en la carpeta `frontend_sistema_pedidos`:

```cmd
cd frontend_sistema_pedidos
ng serve
```

O para que abra automáticamente el navegador:
```cmd
ng serve --open
```

**Salida esperada:**
```
Angular Live Development Server is listening on localhost:4200
Compiled successfully.
```

**Dejar esta ventana abierta.**

---

### Paso 4: Acceder al Sistema

Abrir navegador (Chrome, Firefox, Edge) y visitar:

```
http://localhost:4200
```

---

## Ejecutar Múltiples Nodos (Sistema Distribuido)

Para probar la replicación completa:

**Terminal 1 - Nodo 1:**
```cmd
cd backend_sistema_pedidos
venv\Scripts\activate
python app.py --nodo nodo1 --puerto 5000
```

**Terminal 2 - Nodo 2:**
```cmd
cd backend_sistema_pedidos
venv\Scripts\activate
python app.py --nodo nodo2 --puerto 5001
```

**Terminal 3 - Nodo 3:**
```cmd
cd backend_sistema_pedidos
venv\Scripts\activate
python app.py --nodo nodo3 --puerto 5002
```

Cada nodo debe correr en una ventana separada de CMD.

---

## Estructura del Proyecto

```
sistemasdistribuidos_sistemapedido/
│
├── backend_sistema_pedidos/
│   ├── app.py                          # Aplicación principal
│   ├── config.py                       # Configuración
│   ├── models.py                       # Modelos de datos
│   ├── requirements.txt                # Dependencias Python
│   ├── routes/                         # Endpoints API
│   ├── services/                       # Lógica de negocio
│   ├── database/                       # Conexiones BD
│   └── venv/                           # Entorno virtual (se crea)
│
├── frontend_sistema_pedidos/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/            # Componentes Angular
│   │   │   ├── models/                # Interfaces TypeScript
│   │   │   ├── services/              # Servicios HTTP
│   │   │   ├── app.component.ts
│   │   │   ├── app.routes.ts
│   │   │   └── app.config.ts
│   │   └── styles.css                 # Estilos globales
│   ├── angular.json
│   ├── package.json
│   └── node_modules/                   # Dependencias (se crea)
│
├── sistema_pedidos.sql                 # Script base de datos
├── contactos.txt
└── README.md
```

---

## Uso de la Aplicación

### 1. Pantalla de Inicio
- Abrir http://localhost:4200
- Clic en "Acceder al Sistema"

### 2. Gestión de Clientes
- Ir a pestaña "Clientes"
- **Crear:** Botón "Nuevo" > Llenar formulario > "Guardar"
- **Editar:** Clic en lápiz > Modificar > "Actualizar"
- **Eliminar:** Clic en papelera > Confirmar

### 3. Gestión de Productos
- Ir a pestaña "Productos"
- **Crear:** Botón "Nuevo" > Llenar datos > "Guardar"
- **Editar:** Clic en lápiz > Modificar > "Actualizar"
- Muestra badge de disponibilidad según stock

### 4. Gestión de Pedidos
- Ir a pestaña "Pedidos"
- **Crear:**
  1. Botón "Nuevo"
  2. Seleccionar cliente
  3. Ingresar dirección
  4. Clic "Agregar Producto"
  5. Seleccionar producto y cantidad
  6. Se calcula precio y total automáticamente
  7. "Crear Pedido"
- **Ver Detalle:** Botón "Ver"
- **Cambiar Estado:** Botón "Estado" > Seleccionar > "Actualizar"
- **Eliminar:** Botón "Eliminar" > Confirmar

### 5. Monitoreo del Sistema
- Ir a pestaña "Sistema"
- Ver estado de nodos (activo/inactivo)
- Ejecutar replicación manual
- Ver estadísticas del sistema

---

## API Endpoints

Base URL: `http://localhost:5000/api`

### Clientes
```
GET    /clientes           Listar todos
GET    /clientes/:id       Obtener uno
POST   /clientes           Crear
PUT    /clientes/:id       Actualizar
DELETE /clientes/:id       Eliminar
```

### Productos
```
GET    /productos          Listar todos
GET    /productos/:id      Obtener uno
POST   /productos          Crear
PUT    /productos/:id      Actualizar
```

### Pedidos
```
GET    /pedidos                   Listar todos
GET    /pedidos/:id               Obtener uno
GET    /pedidos/cliente/:id       Por cliente
POST   /pedidos                   Crear
PUT    /pedidos/:id/estado        Cambiar estado
DELETE /pedidos/:id               Eliminar
```

### Sistema
```
GET    /info                      Información del nodo
GET    /health                    Health check
GET    /health/verificar-replicas Verificar réplicas
POST   /replicacion/replicar      Ejecutar replicación
```

---

## Solución de Problemas Comunes

### Error: Puerto 5000 ya en uso

```cmd
netstat -ano | findstr :5000
taskkill /PID <numero_PID> /F
```

### Error: Puerto 4200 ya en uso

```cmd
netstat -ano | findstr :4200
taskkill /PID <numero_PID> /F
```

### Error: No se puede conectar a MySQL

1. Verificar que MySQL esté corriendo (services.msc)
2. Verificar usuario y contraseña en la configuración
3. Probar conexión:
```cmd
mysql -u root -p
```

### Error: Módulo Python no encontrado

Asegurarse que el entorno virtual esté activado:
```cmd
venv\Scripts\activate
pip install -r requirements.txt
```

### Error: ng no reconocido

Reinstalar Angular CLI:
```cmd
npm install -g @angular/cli@17
```

Si persiste, cerrar y abrir nueva ventana de CMD.

### Error: Access Denied MySQL

Crear nuevo usuario:
```sql
CREATE USER 'pedidos_user'@'localhost' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON sistema_pedidos.* TO 'pedidos_user'@'localhost';
FLUSH PRIVILEGES;
```

### Error: CORS bloqueado

Ya está resuelto con Flask-CORS en el backend. Si persiste:
1. Verificar que Flask-CORS esté instalado
2. Reiniciar backend
3. Limpiar caché del navegador (Ctrl + Shift + Del)

### Error: Java no encontrado (para Derby)

1. Verificar instalación:
```cmd
java -version
```

2. Configurar JAVA_HOME:
```cmd
setx JAVA_HOME "C:\Program Files\Java\jdk-17"
setx PATH "%PATH%;%JAVA_HOME%\bin"
```

3. Reiniciar CMD

---

## Script SQL Completo

Crear archivo `sistema_pedidos.sql` con:

```sql
CREATE DATABASE IF NOT EXISTS sistema_pedidos 
CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE sistema_pedidos;

CREATE TABLE IF NOT EXISTS clientes (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    telefono VARCHAR(20),
    direccion VARCHAR(255),
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_email (email)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS productos (
    id_producto INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10, 2) NOT NULL,
    stock INT NOT NULL DEFAULT 0,
    estado ENUM('activo', 'inactivo') DEFAULT 'activo',
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    fecha_actualizacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_nombre (nombre)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS pedidos (
    id_pedido INT AUTO_INCREMENT PRIMARY KEY,
    id_cliente INT NOT NULL,
    fecha_pedido TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    estado ENUM('pendiente', 'en_proceso', 'enviado', 'entregado', 'cancelado') DEFAULT 'pendiente',
    total DECIMAL(10, 2) NOT NULL,
    direccion_envio VARCHAR(255) NOT NULL,
    nodo_procesado VARCHAR(50) NOT NULL,
    FOREIGN KEY (id_cliente) REFERENCES clientes(id_cliente) ON DELETE CASCADE,
    INDEX idx_cliente (id_cliente),
    INDEX idx_estado (estado)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS detalles_pedido (
    id_detalle INT AUTO_INCREMENT PRIMARY KEY,
    id_pedido INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (id_pedido) REFERENCES pedidos(id_pedido) ON DELETE CASCADE,
    FOREIGN KEY (id_producto) REFERENCES productos(id_producto),
    INDEX idx_pedido (id_pedido)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT INTO clientes (nombre, email, telefono, direccion) VALUES
('Juan Perez', 'juan.perez@email.com', '3001234567', 'Calle 10 #20-30, Bogota'),
('Maria Lopez', 'maria.lopez@email.com', '3109876543', 'Carrera 15 #50-40, Medellin');

INSERT INTO productos (nombre, descripcion, precio, stock) VALUES
('Laptop HP 15', 'Laptop HP 15 pulgadas, Intel Core i5, 8GB RAM', 1500000.00, 10),
('Mouse Logitech', 'Mouse inalambrico Logitech MX Master 3', 45000.00, 50),
('Teclado Mecanico', 'Teclado mecanico RGB Logitech G Pro', 250000.00, 25),
('Monitor LG 24', 'Monitor LG 24 pulgadas Full HD IPS', 450000.00, 15);
```

---

## Detener el Sistema

### Detener Backend:
En la ventana del backend, presionar:
```
Ctrl + C
```

### Detener Frontend:
En la ventana del frontend, presionar:
```
Ctrl + C
```

### Detener MySQL:
```cmd
net stop MySQL80
```

O desde services.msc

---

## Comandos Útiles

### Backend

**Activar entorno virtual:**
```cmd
venv\Scripts\activate
```

**Desactivar entorno virtual:**
```cmd
deactivate
```

**Ver paquetes instalados:**
```cmd
pip list
```

**Actualizar pip:**
```cmd
python -m pip install --upgrade pip
```

### Frontend

**Ver versión de Angular:**
```cmd
ng version
```

**Limpiar caché npm:**
```cmd
npm cache clean --force
```

**Reinstalar dependencias:**
```cmd
rmdir /s /q node_modules
del package-lock.json
npm install
```

**Build de producción:**
```cmd
ng build --configuration production
```

### MySQL

**Conectar a MySQL:**
```cmd
mysql -u root -p
```

**Ver bases de datos:**
```sql
SHOW DATABASES;
```

**Ver tablas:**
```sql
USE sistema_pedidos;
SHOW TABLES;
```

**Backup de base de datos:**
```cmd
mysqldump -u root -p sistema_pedidos > backup.sql
```

**Restaurar backup:**
```cmd
mysql -u root -p sistema_pedidos < backup.sql
```

---

## Checklist de Instalación

Marcar cada paso completado:

**Requisitos previos:**
- [ ] Python instalado
- [ ] MySQL instalado y corriendo
- [ ] Java JDK instalado
- [ ] Node.js y npm instalados

**Backend:**
- [ ] Entorno virtual creado
- [ ] Entorno virtual activado
- [ ] Dependencias instaladas
- [ ] Base de datos creada
- [ ] Tablas creadas
- [ ] Configuración MySQL correcta
- [ ] Backend ejecutándose sin errores

**Frontend:**
- [ ] Angular CLI instalado
- [ ] Dependencias instaladas
- [ ] Frontend ejecutándose sin errores
- [ ] Página carga en navegador

**Funcionalidad:**
- [ ] Puedo crear clientes
- [ ] Puedo editar clientes
- [ ] Puedo crear productos
- [ ] Puedo editar productos
- [ ] Puedo crear pedidos
- [ ] Los precios se cargan automáticamente
- [ ] El total se calcula correctamente
- [ ] Puedo ver detalle de pedidos
- [ ] Puedo cambiar estado de pedidos

---

## Información del Proyecto

**Desarrollador:** Doris Arzuaga, Gabriela Zabaleta, Diego Luna, Jesus Egea  
**Universidad:** Universidad Cooperativa de Colombia  
**Facultad:** Ingeniería  
**Asignatura:** Sistemas Distribuidos  
**Semestre:** 6to Semestre  
**Año:** 2025

---

## Contacto y Soporte

Para dudas o problemas, consultar el archivo `contactos.txt` en la raíz del proyecto.

---

## Notas Finales

- Mantener las ventanas de CMD abiertas mientras uses el sistema
- El backend debe estar corriendo antes de usar el frontend
- MySQL debe estar corriendo antes de iniciar el backend
- Los datos se guardan en MySQL permanentemente
- Derby guarda logs de replicación automáticamente
- Para detener, usar Ctrl + C en cada ventana

**Version:** 1.0.0  
**Ultima actualizacion:** Noviembre 2025
