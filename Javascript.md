# GUÍA COMPLETA DEL SISTEMA JAVASCRIPT - GESTIÓN AGROPECUARIA
## Universidad de Ibagué - Desarrollo de Aplicaciones Empresariales

---

## 📚 TABLA DE CONTENIDOS

1. [Introducción y Arquitectura General](#1-introducción-y-arquitectura-general)
2. [Los 4 Módulos del Sistema](#2-los-4-módulos-del-sistema)
3. [Flujo de Datos Completo](#3-flujo-de-datos-completo)
4. [Conexión HTTP con el Servidor](#4-conexión-http-con-el-servidor)
5. [Ejemplos Paso a Paso](#5-ejemplos-paso-a-paso)
6. [Relación Maestro-Detalle](#6-relación-maestro-detalle)
7. [Gestión de Estados](#7-gestión-de-estados)
8. [Manejo de Errores](#8-manejo-de-errores)
9. [Diagrama de Flujo Visual](#9-diagrama-de-flujo-visual)
10. [Conceptos Clave para la Presentación](#10-conceptos-clave-para-la-presentación)

---

## 1. INTRODUCCIÓN Y ARQUITECTURA GENERAL

### 1.1 ¿Qué es este sistema?

Este es un **sistema web** que permite gestionar productos agrícolas y sus cosechas. Es como una aplicación de administración que funciona en el navegador, pero sin usar frameworks complejos como React o Angular - todo está hecho con **JavaScript vanilla** (JavaScript puro).

### 1.2 Arquitectura Cliente-Servidor

```
┌─────────────────────────────────────────────────┐
│                   NAVEGADOR                     │
│  (Cliente Web - HTML + CSS + JavaScript)       │
│                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │ config.js│→ │  api.js  │→ │  ui.js   │     │
│  └──────────┘  └──────────┘  └──────────┘     │
│       ↓              ↓              ↓          │
│  ┌───────────────────────────────────────┐    │
│  │          app.js (Controlador)         │    │
│  └───────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
                      ↕
              Internet (HTTP)
                      ↕
┌─────────────────────────────────────────────────┐
│           SERVIDOR (Puerto 8081)                │
│        API REST en Java Spring Boot             │
│                                                 │
│  ┌─────────────────────────────────────┐       │
│  │    Base de Datos (H2 o MySQL)       │       │
│  └─────────────────────────────────────┘       │
└─────────────────────────────────────────────────┘
```

**Analogía:**
- El **Cliente Web** es como un restaurante donde los clientes (usuarios) hacen pedidos
- El **Servidor** es como la cocina que prepara la comida
- Las **peticiones HTTP** son los meseros que llevan los pedidos de ida y vuelta

### 1.3 Separación de Responsabilidades

El código está dividido en **4 capas** independientes, siguiendo el principio de "cada módulo hace solo una cosa":

| Módulo | Responsabilidad | Analogía |
|--------|----------------|----------|
| `config.js` | Configuración global | El menú del restaurante |
| `api.js` | Comunicación con servidor | Los meseros |
| `ui.js` | Manipulación del DOM | Los platos y presentación |
| `app.js` | Lógica de negocio | El gerente/coordinador |

---

## 2. LOS 4 MÓDULOS DEL SISTEMA

### 2.1 CONFIG.JS - La Configuración

**¿Qué hace?**
Define todas las constantes del sistema: URLs, tipos de cultivos, mensajes, validaciones, etc.

**¿Por qué existe?**
Para tener todos los valores importantes en un solo lugar. Si cambias la URL del servidor, solo editas un archivo.

**Estructura:**

```javascript
const CONFIG = Object.freeze({
    // URL del servidor
    API_BASE_URL: 'http://localhost:8081/api',

    // Endpoints (rutas de la API)
    ENDPOINTS: {
        PRODUCTOS: '/productos',
        COSECHAS: '/cosechas',
        // ...
    },

    // Datos de referencia
    TIPOS_CULTIVO: ['Café', 'Arroz', 'Maíz', ...],
    CALIDADES: ['Premium', 'Estándar', 'Baja'],

    // Validaciones
    VALIDACIONES: {
        MIN_HECTAREAS: 0.1,
        MAX_HECTAREAS: 10000
    },

    // Mensajes
    MENSAJES: {
        PRODUCTO_CREADO: 'Producto creado exitosamente',
        ERROR_CREAR_PRODUCTO: 'Error al crear producto'
    }
});
```

**Importante:** `Object.freeze()` hace que el objeto sea **inmutable** (no se puede modificar después de crearse).

---

### 2.2 API.JS - La Capa de Comunicación

**¿Qué hace?**
Maneja TODAS las comunicaciones HTTP con el servidor. Es el único módulo que usa `fetch()`.

**Método principal: `API.request()`**

```javascript
async request(endpoint, method = 'GET', data = null) {
    const url = `${CONFIG.API_BASE_URL}${endpoint}`;

    const opciones = {
        method: method,
        headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        }
    };

    // Si enviamos datos (POST, PUT), los convertimos a JSON
    if (data && method !== 'GET') {
        opciones.body = JSON.stringify(data);
    }

    // Hacer la petición con timeout de 10 segundos
    const respuesta = await Promise.race([
        fetch(url, opciones),
        new Promise((_, reject) =>
            setTimeout(() => reject(new Error('Timeout')), 10000)
        )
    ]);

    // Convertir respuesta a JSON
    const json = await respuesta.json();

    return json.data; // Devolver solo los datos
}
```

**Métodos específicos:**

```javascript
// OBTENER TODOS LOS PRODUCTOS
async obtenerProductos() {
    return await this.request(CONFIG.ENDPOINTS.PRODUCTOS, 'GET');
}

// OBTENER UN PRODUCTO POR ID
async obtenerProductoPorId(id) {
    return await this.request(`${CONFIG.ENDPOINTS.PRODUCTOS}/${id}`, 'GET');
}

// CREAR PRODUCTO
async crearProducto(datos) {
    return await this.request(CONFIG.ENDPOINTS.PRODUCTOS, 'POST', datos);
}

// ACTUALIZAR PRODUCTO
async actualizarProducto(id, datos) {
    return await this.request(`${CONFIG.ENDPOINTS.PRODUCTOS}/${id}`, 'PUT', datos);
}

// ELIMINAR PRODUCTO
async eliminarProducto(id) {
    return await this.request(`${CONFIG.ENDPOINTS.PRODUCTOS}/${id}`, 'DELETE');
}
```

**Utilidades de formato:**

```javascript
// Formatear número con separadores de miles
formatearNumero(numero, decimales = 0) {
    return new Intl.NumberFormat('es-CO', {
        minimumFractionDigits: decimales,
        maximumFractionDigits: decimales
    }).format(numero);
}

// Formatear moneda colombiana
formatearMoneda(valor) {
    return new Intl.NumberFormat('es-CO', {
        style: 'currency',
        currency: 'COP',
        minimumFractionDigits: 0
    }).format(valor);
}

// Formatear fecha desde API
formatearFechaDesdeAPI(fechaISO) {
    const fecha = new Date(fechaISO);
    return fecha.toLocaleDateString('es-CO') + ' ' +
           fecha.toLocaleTimeString('es-CO', {hour: '2-digit', minute: '2-digit'});
}
```

---

### 2.3 UI.JS - La Capa de Presentación

**¿Qué hace?**
Manipula el DOM (Document Object Model). Es el único módulo que puede modificar HTML directamente.

**NO hace:**
- Lógica de negocio
- Validaciones
- Llamadas a la API

**Estado interno:**

```javascript
const UI = {
    state: {
        productoSeleccionadoMaestro: null,  // ID del producto seleccionado
        productoIdEdicion: null,             // ID del producto siendo editado
        cosechaIdEdicion: null               // ID de la cosecha siendo editada
    },

    // ... métodos
};
```

**Funciones principales:**

```javascript
// 1. MOSTRAR/OCULTAR FORMULARIOS
mostrarFormularioCrearProducto() {
    const container = document.getElementById('form-crear-producto-container');
    const form = document.getElementById('form-crear-producto');

    form.reset(); // Limpiar campos
    container.classList.remove('hidden'); // Mostrar
    container.scrollIntoView({ behavior: 'smooth' }); // Scroll suave
}

ocultarFormularioCrearProducto() {
    const container = document.getElementById('form-crear-producto-container');
    container.classList.add('hidden'); // Ocultar
}

// 2. RENDERIZAR TABLAS
renderizarTablaProductos(productos) {
    const tbody = document.getElementById('tabla-productos-body');
    tbody.innerHTML = ''; // Limpiar tabla

    if (productos.length === 0) {
        tbody.innerHTML = `
            <tr>
                <td colspan="7" class="text-center">No hay productos</td>
            </tr>
        `;
        return;
    }

    // Crear fila por cada producto
    productos.forEach(producto => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
            <td>${producto.id}</td>
            <td><strong>${producto.nombre}</strong></td>
            <td>${producto.tipoCultivo}</td>
            <td>${API.formatearNumero(producto.hectareasCultivadas, 2)} ha</td>
            <td>${API.formatearNumero(producto.cantidadProducida)} kg</td>
            <td>${API.formatearMoneda(producto.precioVenta)}</td>
            <td>
                <button class="btn btn-info btn-sm"
                        onclick="APP.verCosechasProducto('${producto.id}')">
                    Ver Cosechas
                </button>
            </td>
        `;
        tbody.appendChild(tr);
    });
}

// 3. OBTENER DATOS DE FORMULARIOS
obtenerDatosFormularioCrearProducto() {
    return {
        nombre: document.getElementById('crear-producto-nombre').value,
        tipoCultivo: document.getElementById('crear-producto-tipo').value,
        hectareasCultivadas: parseFloat(document.getElementById('crear-producto-hectareas').value),
        cantidadProducida: parseInt(document.getElementById('crear-producto-cantidad').value),
        precioVenta: parseFloat(document.getElementById('crear-producto-precio').value),
        costoProduccion: parseFloat(document.getElementById('crear-producto-costo').value),
        temporada: document.getElementById('crear-producto-temporada').value,
        tipoSuelo: document.getElementById('crear-producto-suelo').value,
        codigoFinca: document.getElementById('crear-producto-finca').value
    };
}

// 4. NOTIFICACIONES
mostrarToast(mensaje, tipo = 'info') {
    const container = document.getElementById('toast-container');

    const toast = document.createElement('div');
    toast.className = `toast ${tipo}`; // 'success', 'error', 'warning', 'info'
    toast.innerHTML = `<div>${mensaje}</div>`;

    container.appendChild(toast);

    // Remover después de 3 segundos
    setTimeout(() => {
        toast.style.opacity = '0';
        setTimeout(() => container.removeChild(toast), 300);
    }, 3000);
}

// 5. MODALES
mostrarLoading() {
    document.getElementById('modal-loading').classList.add('show');
}

ocultarLoading() {
    document.getElementById('modal-loading').classList.remove('show');
}

mostrarConfirmacion(mensaje, callback) {
    const modal = document.getElementById('modal-confirmacion');
    document.getElementById('modal-mensaje').textContent = mensaje;
    modal.classList.add('show');

    // Configurar botones
    document.getElementById('modal-confirmar').onclick = () => {
        modal.classList.remove('show');
        callback(true);
    };

    document.getElementById('modal-cancelar').onclick = () => {
        modal.classList.remove('show');
        callback(false);
    };
}
```

---

### 2.4 APP.JS - El Controlador

**¿Qué hace?**
Coordina todo: maneja eventos, valida datos, llama a la API, actualiza la UI.

**Estructura:**

```javascript
const APP = {
    // INICIALIZACIÓN
    async inicializar() {
        this.configurarEventListeners();
        UI.cargarOpcionesSelects();
        await this.cargarDatosIniciales();
        await this.verificarParametrosURL();
    },

    // CONFIGURAR EVENTOS
    configurarEventListeners() {
        // Botón crear producto
        document.getElementById('btn-crear-producto')?.addEventListener('click', () => {
            UI.mostrarFormularioCrearProducto();
        });

        // Submit formulario crear
        document.getElementById('form-crear-producto')?.addEventListener('submit', (e) => {
            e.preventDefault();
            this.crearProducto();
        });

        // ... más eventos
    },

    // OPERACIONES CRUD
    async listarProductos() { /* ... */ },
    async crearProducto() { /* ... */ },
    async actualizarProducto() { /* ... */ },
    async eliminarProducto(id) { /* ... */ },

    // VALIDACIONES
    validarDatosProducto(datos) { /* ... */ }
};
```

---

## 3. FLUJO DE DATOS COMPLETO

### 3.1 Carga Inicial de la Página

```
┌─────────────────────────────────────────────────────┐
│  1. Usuario abre productos.html                    │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  2. HTML carga scripts en orden:                   │
│     a) components-loader.js (carga header/nav)     │
│     b) config.js                                   │
│     c) api.js                                      │
│     d) ui.js                                       │
│     e) app.js                                      │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  3. Evento DOMContentLoaded dispara:               │
│     APP.inicializar()                              │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  4. APP.inicializar() ejecuta:                     │
│     a) configurarEventListeners()                  │
│     b) UI.cargarOpcionesSelects()                  │
│     c) cargarDatosIniciales()                      │
│     d) verificarParametrosURL()                    │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  5. cargarDatosIniciales() hace peticiones HTTP:   │
│     - API.obtenerProductos()                       │
│     - API.obtenerCosechas() (para estadísticas)    │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  6. UI.renderizarTablaProductos(productos)         │
│     Muestra los productos en la tabla              │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│  7. Sistema listo para interactuar                 │
└─────────────────────────────────────────────────────┘
```

---

## 4. CONEXIÓN HTTP CON EL SERVIDOR

### 4.1 Anatomía de una Petición HTTP

```javascript
// EJEMPLO: Crear un producto

// 1. DATOS DEL FORMULARIO (extraídos por UI.js)
const datos = {
    nombre: "Café Arábica Premium",
    tipoCultivo: "Café",
    hectareasCultivadas: 5.5,
    cantidadProducida: 9500,
    precioVenta: 8500,
    costoProduccion: 2800000,
    temporada: "Todo el año",
    tipoSuelo: "Volcánico",
    codigoFinca: "F001"
};

// 2. PETICIÓN HTTP (manejada por API.js)
fetch('http://localhost:8081/api/productos', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
    },
    body: JSON.stringify(datos) // Convertir objeto a JSON
});

// 3. SERVIDOR PROCESA Y RESPONDE
{
    "data": {
        "id": "PROD001",
        "nombre": "Café Arábica Premium",
        "tipoCultivo": "Café",
        // ... resto de campos
    },
    "message": "Producto creado exitosamente"
}

// 4. API.js EXTRAE LOS DATOS
return json.data; // Solo devuelve el objeto producto, no el wrapper

// 5. APP.js ACTUALIZA LA UI
UI.mostrarToast('Producto creado exitosamente', 'success');
UI.ocultarFormularioCrearProducto();
await this.listarProductos(); // Recargar tabla
```

### 4.2 Verbos HTTP y Operaciones CRUD

| Operación | Verbo HTTP | Endpoint | Body |
|-----------|-----------|----------|------|
| **Create** | POST | `/productos` | Datos del producto |
| **Read (todos)** | GET | `/productos` | - |
| **Read (uno)** | GET | `/productos/PROD001` | - |
| **Update** | PUT | `/productos/PROD001` | Datos actualizados |
| **Delete** | DELETE | `/productos/PROD001` | - |

### 4.3 Manejo de Promesas y Async/Await

```javascript
// ❌ FORMA ANTIGUA (Callback Hell)
API.obtenerProductos(function(productos) {
    UI.renderizarTablaProductos(productos, function() {
        API.obtenerCosechas(function(cosechas) {
            // ...
        });
    });
});

// ✅ FORMA MODERNA (Async/Await)
async function cargarDatos() {
    try {
        UI.mostrarLoading();

        const productos = await API.obtenerProductos();
        UI.renderizarTablaProductos(productos);

        const cosechas = await API.obtenerCosechas();
        UI.renderizarTablaCosechas(cosechas);

        UI.ocultarLoading();
    } catch (error) {
        UI.ocultarLoading();
        UI.mostrarToast('Error al cargar datos', 'error');
    }
}
```

**Ventajas de async/await:**
- Código más legible (parece síncrono pero es asíncrono)
- Manejo de errores más simple con try/catch
- No hay "callback hell"

---

## 5. EJEMPLOS PASO A PASO

### 5.1 CREAR UN PRODUCTO (Flujo Completo)

```
PASO 1: Usuario hace clic en "Crear Producto"
════════════════════════════════════════════════
Event Listener en app.js (línea 98):
    document.getElementById('btn-crear-producto').addEventListener('click', () => {
        UI.mostrarFormularioCrearProducto();
    });

UI.js ejecuta (línea 50):
    - form.reset() para limpiar campos
    - container.classList.remove('hidden') para mostrar formulario
    - container.scrollIntoView() para hacer scroll suave


PASO 2: Usuario llena el formulario y hace clic en "Crear Producto"
══════════════════════════════════════════════════════════════════
Event Listener en app.js (línea 116):
    document.getElementById('form-crear-producto').addEventListener('submit', (e) => {
        e.preventDefault(); // Evitar recarga de página
        this.crearProducto();
    });


PASO 3: APP.crearProducto() se ejecuta
════════════════════════════════════════
app.js (línea 315):

async crearProducto() {
    // 1. Obtener datos del formulario
    const datos = UI.obtenerDatosFormularioCrearProducto();

    // 2. Validar datos
    if (!this.validarDatosProducto(datos)) {
        return; // Si no es válido, detener
    }

    // 3. Mostrar loading
    UI.mostrarLoading();

    // 4. Llamar a la API
    try {
        await API.crearProducto(datos);

        // 5. Si todo salió bien:
        UI.ocultarLoading();
        UI.mostrarToast('Producto creado exitosamente', 'success');
        UI.ocultarFormularioCrearProducto();

        // 6. Recargar tabla
        await this.listarProductos();

        // 7. Recargar select de productos (para cosechas)
        await UI.cargarProductosEnSelect();

    } catch (error) {
        // Si hubo error:
        UI.ocultarLoading();
        UI.mostrarToast('Error al crear producto', 'error');
        console.error(error);
    }
}


PASO 4: APP.validarDatosProducto(datos)
════════════════════════════════════════
app.js (línea 410):

validarDatosProducto(datos) {
    // Validar campos obligatorios
    if (!datos.nombre || !datos.tipoCultivo) {
        UI.mostrarToast('Complete los campos obligatorios', 'warning');
        return false;
    }

    // Validar rangos numéricos
    if (datos.hectareasCultivadas < 0.1 || datos.hectareasCultivadas > 10000) {
        UI.mostrarToast('Las hectáreas deben estar entre 0.1 y 10000', 'warning');
        return false;
    }

    if (datos.cantidadProducida < 1) {
        UI.mostrarToast('La cantidad debe ser mayor a 0', 'warning');
        return false;
    }

    if (datos.precioVenta < 100) {
        UI.mostrarToast('El precio debe ser mayor a $100', 'warning');
        return false;
    }

    return true; // Todos los datos son válidos
}


PASO 5: API.crearProducto(datos)
═════════════════════════════════
api.js (línea 45):

async crearProducto(datos) {
    return await this.request(
        CONFIG.ENDPOINTS.PRODUCTOS,  // '/productos'
        'POST',                       // Método HTTP
        datos                         // Body de la petición
    );
}

Internamente, API.request() hace:
    1. Construye URL: http://localhost:8081/api/productos
    2. Configura headers: Content-Type: application/json
    3. Convierte datos a JSON: JSON.stringify(datos)
    4. Ejecuta fetch() con timeout de 10 segundos
    5. Espera respuesta del servidor
    6. Convierte respuesta a JSON
    7. Devuelve json.data


PASO 6: Servidor responde
══════════════════════════
Servidor Java Spring Boot:
    1. Recibe petición POST en /api/productos
    2. Valida datos
    3. Genera ID único: "PROD001"
    4. Guarda en base de datos
    5. Devuelve respuesta:

    {
        "data": {
            "id": "PROD001",
            "nombre": "Café Arábica Premium",
            "tipoCultivo": "Café",
            "hectareasCultivadas": 5.5,
            "cantidadProducida": 9500,
            "precioVenta": 8500.0,
            "costoProduccion": 2800000.0,
            "temporada": "Todo el año",
            "tipoSuelo": "Volcánico",
            "codigoFinca": "F001"
        },
        "message": "Producto creado exitosamente"
    }


PASO 7: UI se actualiza
════════════════════════
1. UI.ocultarLoading() → Quita spinner de carga
2. UI.mostrarToast('Producto creado...', 'success') → Notificación verde
3. UI.ocultarFormularioCrearProducto() → Esconde formulario
4. APP.listarProductos() → Recarga tabla con nuevo producto
5. UI.cargarProductosEnSelect() → Actualiza dropdown de productos
```

### 5.2 VER COSECHAS DE UN PRODUCTO

```
PASO 1: Usuario hace clic en "Ver Cosechas" de un producto
════════════════════════════════════════════════════════════
Desde la tabla de productos (ui.js línea 342):

<button onclick="APP.verCosechasProducto('PROD001')">
    Ver Cosechas
</button>


PASO 2: APP.verCosechasProducto(productoId) se ejecuta
════════════════════════════════════════════════════════
app.js (línea 650):

async verCosechasProducto(productoId) {
    // Navegar a maestro-detalle.html con parámetro URL
    window.location.href = `maestro-detalle.html?productoId=${productoId}`;
}

Esto cambia la URL a: maestro-detalle.html?productoId=PROD001


PASO 3: Página maestro-detalle.html se carga
═════════════════════════════════════════════
Al cargar, app.js ejecuta APP.inicializar():
    1. configurarEventListeners()
    2. cargarDatosIniciales()
       ↳ cargarMaestroDetalle() → Carga lista de productos
    3. verificarParametrosURL() ← AQUÍ ES LA CLAVE


PASO 4: APP.verificarParametrosURL() detecta el parámetro
═══════════════════════════════════════════════════════════
app.js (línea 73):

async verificarParametrosURL() {
    const urlParams = new URLSearchParams(window.location.search);
    const productoId = urlParams.get('productoId'); // 'PROD001'

    if (productoId && document.getElementById('lista-productos-maestro')) {
        // Esperar 500ms para que el DOM esté listo
        setTimeout(() => {
            UI.seleccionarProductoMaestro(productoId);
        }, 500);
    }
}


PASO 5: UI.seleccionarProductoMaestro('PROD001')
═════════════════════════════════════════════════
ui.js (línea 448):

async seleccionarProductoMaestro(productoId) {
    // 1. Actualizar estado
    this.state.productoSeleccionadoMaestro = productoId;

    // 2. Marcar producto como seleccionado visualmente
    document.querySelectorAll('.producto-item').forEach(item => {
        item.classList.remove('selected');
    });
    document.querySelector(`[data-producto-id="${productoId}"]`)
        ?.classList.add('selected');

    // 3. Mostrar panel de detalle
    document.getElementById('detalle-vacio').classList.add('hidden');
    document.getElementById('detalle-producto').classList.remove('hidden');

    // 4. Cargar datos del producto
    UI.mostrarLoading();

    const producto = await API.obtenerProductoPorId(productoId);
    this.mostrarDetalleProducto(producto);

    // 5. Cargar cosechas del producto
    const cosechas = await API.obtenerCosechasDeProducto(productoId);
    this.mostrarCosechasDelProducto(cosechas);

    // 6. Cargar estadísticas
    const estadisticas = await API.obtenerEstadisticasProducto(productoId);
    this.mostrarEstadisticasProducto(estadisticas);

    UI.ocultarLoading();
}


PASO 6: Se muestran las cosechas
═════════════════════════════════
ui.js (línea 537):

mostrarCosechasDelProducto(cosechas) {
    const tbody = document.getElementById('tabla-cosechas-producto');
    tbody.innerHTML = '';

    if (cosechas.length === 0) {
        tbody.innerHTML = `
            <tr>
                <td colspan="6">No hay cosechas para este producto</td>
            </tr>
        `;
        return;
    }

    cosechas.forEach(cosecha => {
        const tr = document.createElement('tr');
        tr.innerHTML = `
            <td>${cosecha.id}</td>
            <td>${API.formatearFechaDesdeAPI(cosecha.fechaCosecha)}</td>
            <td>${API.formatearNumero(cosecha.cantidadRecolectada)} kg</td>
            <td><span class="badge">${cosecha.calidadProducto}</span></td>
            <td>${cosecha.estadoCosecha}</td>
            <td>
                <button onclick="APP.editarCosechaDeProducto('${productoId}', '${cosecha.id}')">
                    Editar
                </button>
                <button onclick="APP.eliminarCosechaDeProducto('${productoId}', '${cosecha.id}')">
                    Eliminar
                </button>
            </td>
        `;
        tbody.appendChild(tr);
    });
}
```

---

## 6. RELACIÓN MAESTRO-DETALLE

### 6.1 ¿Qué es Maestro-Detalle?

Es un patrón de diseño donde:
- **MAESTRO** = Productos (la entidad principal)
- **DETALLE** = Cosechas (las entidades relacionadas)

**Analogía:**
- Un **producto** (maestro) es como un cliente bancario
- Las **cosechas** (detalle) son como las transacciones del cliente
- Un cliente puede tener muchas transacciones, pero cada transacción pertenece a un solo cliente

### 6.2 Endpoints Maestro-Detalle

```javascript
// ENDPOINTS ESTÁNDAR (independientes)
GET    /api/productos          → Todos los productos
GET    /api/cosechas           → Todas las cosechas

// ENDPOINTS MAESTRO-DETALLE (relacionados)
GET    /api/productos/{id}/cosechas              → Cosechas de un producto
POST   /api/productos/{id}/cosechas              → Crear cosecha para producto
GET    /api/productos/{id}/cosechas/{cosechaId}  → Una cosecha específica
PUT    /api/productos/{id}/cosechas/{cosechaId}  → Actualizar cosecha
DELETE /api/productos/{id}/cosechas/{cosechaId}  → Eliminar cosecha
GET    /api/productos/{id}/cosechas/estadisticas → Estadísticas del producto
```

### 6.3 Implementación en api.js

```javascript
// OBTENER COSECHAS DE UN PRODUCTO
async obtenerCosechasDeProducto(productoId) {
    return await this.request(
        `${CONFIG.ENDPOINTS.PRODUCTOS}/${productoId}/cosechas`,
        'GET'
    );
}

// CREAR COSECHA PARA UN PRODUCTO
async crearCosechaParaProducto(productoId, datos) {
    return await this.request(
        `${CONFIG.ENDPOINTS.PRODUCTOS}/${productoId}/cosechas`,
        'POST',
        datos
    );
}

// ACTUALIZAR COSECHA DE UN PRODUCTO
async actualizarCosechaDeProducto(productoId, cosechaId, datos) {
    return await this.request(
        `${CONFIG.ENDPOINTS.PRODUCTOS}/${productoId}/cosechas/${cosechaId}`,
        'PUT',
        datos
    );
}

// OBTENER ESTADÍSTICAS DEL PRODUCTO
async obtenerEstadisticasProducto(productoId) {
    return await this.request(
        `${CONFIG.ENDPOINTS.PRODUCTOS}/${productoId}/cosechas/estadisticas`,
        'GET'
    );
}
```

### 6.4 Respuesta de Estadísticas

```javascript
// GET /api/productos/PROD001/cosechas/estadisticas

{
    "data": {
        "totalCosechas": 15,
        "cantidadTotalRecolectada": 142500,  // kg
        "promedioRecoleccion": 9500,         // kg por cosecha
        "costoTotalManoObra": 14400000       // pesos
    },
    "message": "Estadísticas obtenidas exitosamente"
}
```

---

## 7. GESTIÓN DE ESTADOS

### 7.1 Estado en UI.js

```javascript
const UI = {
    state: {
        // Producto seleccionado en maestro-detalle
        productoSeleccionadoMaestro: null,

        // ID del producto siendo editado
        productoIdEdicion: null,

        // ID de la cosecha siendo editada
        cosechaIdEdicion: null
    }
};
```

**¿Por qué necesitamos estado?**

Sin estado, no sabríamos:
- Qué producto está viendo el usuario en maestro-detalle
- Qué producto/cosecha se está editando cuando se hace clic en "Actualizar"

**Ejemplo:**

```javascript
// Usuario hace clic en "Editar" de un producto
async editarProducto(id) {
    const producto = await API.obtenerProductoPorId(id);

    // GUARDAMOS EL ID EN EL ESTADO
    UI.state.productoIdEdicion = id;

    // Mostramos formulario con datos
    UI.mostrarFormularioEditarProducto(producto);
}

// Usuario modifica datos y hace clic en "Actualizar"
async actualizarProducto() {
    const datos = UI.obtenerDatosFormularioEditarProducto();

    // USAMOS EL ID DEL ESTADO
    const id = UI.state.productoIdEdicion;

    await API.actualizarProducto(id, datos);
}
```

### 7.2 Parámetros URL como Estado

```javascript
// URL: maestro-detalle.html?productoId=PROD001

async verificarParametrosURL() {
    const params = new URLSearchParams(window.location.search);
    const productoId = params.get('productoId');

    if (productoId) {
        // El estado viene de la URL
        UI.seleccionarProductoMaestro(productoId);
    }
}
```

**Ventajas:**
- La URL es "compartible" (puedes copiarla y enviarla)
- El estado persiste al recargar la página
- Funciona con el botón "Atrás" del navegador

---

## 8. MANEJO DE ERRORES

### 8.1 Niveles de Manejo de Errores

```
┌─────────────────────────────────────────┐
│  1. API.request() - Errores de red     │
│     - Timeout                          │
│     - Servidor caído                   │
│     - Respuesta no-JSON                │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  2. API.crearProducto() - Errores API  │
│     - 400 Bad Request                  │
│     - 404 Not Found                    │
│     - 500 Server Error                 │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  3. APP.crearProducto() - Try/Catch    │
│     - Captura cualquier error          │
│     - Muestra toast de error           │
│     - Oculta loading                   │
└─────────────────────────────────────────┘
```

### 8.2 Implementación

```javascript
// API.JS - Nivel 1
async request(endpoint, method = 'GET', data = null) {
    try {
        const url = `${CONFIG.API_BASE_URL}${endpoint}`;

        // Timeout de 10 segundos
        const respuesta = await Promise.race([
            fetch(url, opciones),
            new Promise((_, reject) =>
                setTimeout(() => reject(new Error('Timeout')), 10000)
            )
        ]);

        // Si la respuesta no es OK (200-299)
        if (!respuesta.ok) {
            throw new Error(`HTTP ${respuesta.status}: ${respuesta.statusText}`);
        }

        const json = await respuesta.json();
        return json.data;

    } catch (error) {
        console.error('[API] Error en request:', error);
        throw error; // Re-lanzar para que APP lo maneje
    }
}

// APP.JS - Nivel 2
async crearProducto() {
    const datos = UI.obtenerDatosFormularioCrearProducto();

    // Validación previa
    if (!this.validarDatosProducto(datos)) {
        return; // No llamar a la API si los datos son inválidos
    }

    try {
        UI.mostrarLoading();

        await API.crearProducto(datos);

        // ✅ ÉXITO
        UI.ocultarLoading();
        UI.mostrarToast('Producto creado exitosamente', 'success');
        UI.ocultarFormularioCrearProducto();
        await this.listarProductos();

    } catch (error) {
        // ❌ ERROR
        UI.ocultarLoading();
        UI.mostrarToast('Error al crear producto', 'error');
        console.error('[APP] Error al crear producto:', error);
    }
}
```

### 8.3 Validación de Datos

```javascript
validarDatosProducto(datos) {
    // 1. Campos obligatorios
    if (!datos.nombre || !datos.tipoCultivo) {
        UI.mostrarToast('Complete los campos obligatorios', 'warning');
        return false;
    }

    // 2. Rangos numéricos
    if (datos.hectareasCultivadas < CONFIG.VALIDACIONES.MIN_HECTAREAS ||
        datos.hectareasCultivadas > CONFIG.VALIDACIONES.MAX_HECTAREAS) {
        UI.mostrarToast(
            `Hectáreas entre ${CONFIG.VALIDACIONES.MIN_HECTAREAS} y ${CONFIG.VALIDACIONES.MAX_HECTAREAS}`,
            'warning'
        );
        return false;
    }

    // 3. Valores mínimos
    if (datos.cantidadProducida < CONFIG.VALIDACIONES.MIN_CANTIDAD) {
        UI.mostrarToast('La cantidad debe ser mayor a 0', 'warning');
        return false;
    }

    if (datos.precioVenta < CONFIG.VALIDACIONES.MIN_PRECIO) {
        UI.mostrarToast('El precio debe ser mayor a $100', 'warning');
        return false;
    }

    return true;
}
```

---

## 9. DIAGRAMA DE FLUJO VISUAL

### 9.1 Arquitectura de Capas

```
┌─────────────────────────────────────────────────────────┐
│                    NAVEGADOR WEB                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌───────────────────────────────────────────────┐    │
│  │              HTML (Vista)                     │    │
│  │  - productos.html                             │    │
│  │  - cosechas.html                              │    │
│  │  - maestro-detalle.html                       │    │
│  │  - estadisticas.html                          │    │
│  └───────────────────────────────────────────────┘    │
│                       ↕                                 │
│  ┌───────────────────────────────────────────────┐    │
│  │         UI.js (Capa de Presentación)          │    │
│  │  - Manipula el DOM                            │    │
│  │  - Renderiza tablas                           │    │
│  │  - Muestra/oculta formularios                 │    │
│  │  - Notificaciones (toasts, modales)           │    │
│  └───────────────────────────────────────────────┘    │
│                       ↕                                 │
│  ┌───────────────────────────────────────────────┐    │
│  │       APP.js (Capa de Lógica de Negocio)      │    │
│  │  - Event listeners                            │    │
│  │  - Validaciones                               │    │
│  │  - Orquestación de operaciones                │    │
│  │  - Coordina UI y API                          │    │
│  └───────────────────────────────────────────────┘    │
│                       ↕                                 │
│  ┌───────────────────────────────────────────────┐    │
│  │        API.js (Capa de Comunicación)          │    │
│  │  - Peticiones HTTP (fetch)                    │    │
│  │  - Manejo de respuestas                       │    │
│  │  - Formateo de datos                          │    │
│  │  - Timeout handling                           │    │
│  └───────────────────────────────────────────────┘    │
│                       ↕                                 │
│  ┌───────────────────────────────────────────────┐    │
│  │        CONFIG.js (Configuración)              │    │
│  │  - URLs y endpoints                           │    │
│  │  - Constantes del sistema                     │    │
│  │  - Validaciones                               │    │
│  │  - Mensajes                                   │    │
│  └───────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
                        ↕
              ══════════════════
              ║  HTTP / JSON   ║
              ══════════════════
                        ↕
┌─────────────────────────────────────────────────────────┐
│          SERVIDOR (http://localhost:8081/api)           │
├─────────────────────────────────────────────────────────┤
│  - Java Spring Boot                                     │
│  - API REST                                             │
│  - Base de datos (H2/MySQL)                             │
└─────────────────────────────────────────────────────────┘
```

### 9.2 Flujo de Operación CRUD Completa

```
           CREAR PRODUCTO

1. USUARIO
   │
   └─> [Clic en "Crear Producto"]
              │
              v
2. UI.js
   │
   └─> mostrarFormularioCrearProducto()
       - Limpia formulario
       - Muestra formulario
       - Hace scroll
              │
              v
3. USUARIO
   │
   └─> [Llena formulario y hace Submit]
              │
              v
4. APP.js
   │
   ├─> obtenerDatosFormularioCrearProducto()
   │   └─> { nombre, tipoCultivo, hectareas, ... }
   │
   ├─> validarDatosProducto(datos)
   │   ├─> ✅ Datos válidos → Continuar
   │   └─> ❌ Datos inválidos → Mostrar toast y DETENER
   │
   ├─> UI.mostrarLoading()
   │
   ├─> API.crearProducto(datos)
   │       │
   │       v
5. API.js
   │
   └─> request('/productos', 'POST', datos)
       ├─> Construye URL completa
       ├─> Configura headers
       ├─> JSON.stringify(datos)
       └─> fetch(url, opciones)
              │
              v
6. SERVIDOR
   │
   ├─> Recibe POST /api/productos
   ├─> Valida datos
   ├─> Genera ID: "PROD001"
   ├─> Guarda en base de datos
   └─> Responde:
       {
         "data": { id, nombre, ... },
         "message": "Producto creado"
       }
              │
              v
7. API.js
   │
   └─> Recibe respuesta
       └─> return json.data
              │
              v
8. APP.js
   │
   ├─> UI.ocultarLoading()
   ├─> UI.mostrarToast('Éxito', 'success')
   ├─> UI.ocultarFormularioCrearProducto()
   ├─> listarProductos() → Recarga tabla
   └─> UI.cargarProductosEnSelect() → Actualiza dropdowns
              │
              v
9. USUARIO
   │
   └─> Ve:
       - Notificación de éxito
       - Formulario cerrado
       - Nuevo producto en la tabla
```

---

## 10. CONCEPTOS CLAVE PARA LA PRESENTACIÓN

### 10.1 Puntos Fuertes del Sistema

**1. Arquitectura Modular**
- Cada módulo tiene una responsabilidad única
- Fácil de mantener y extender
- Código organizado y legible

**2. Separación de Responsabilidades**
- CONFIG.js: Configuración centralizada
- API.js: Toda la comunicación HTTP en un lugar
- UI.js: Toda la manipulación del DOM en un lugar
- APP.js: Lógica de negocio y coordinación

**3. Patrón Maestro-Detalle**
- Implementación correcta de relaciones uno-a-muchos
- Endpoints especializados para operaciones relacionadas
- UI intuitiva con navegación contextual

**4. Manejo Robusto de Errores**
- Try/catch en todos los niveles
- Timeout para evitar esperas infinitas
- Notificaciones claras al usuario
- Logs en consola para debugging

**5. Experiencia de Usuario**
- Loading spinners durante operaciones
- Toasts de confirmación/error
- Confirmaciones para operaciones destructivas
- Scroll suave a formularios
- Validación en tiempo real

### 10.2 Decisiones de Diseño Importantes

**¿Por qué JavaScript Vanilla y no un Framework?**
- Requisitos del curso: demostrar conocimiento de fundamentos
- Menos complejidad de aprendizaje
- No hay dependencias externas
- Total control sobre el código

**¿Por qué async/await en lugar de Promises?**
- Código más legible
- Manejo de errores más simple
- Sintaxis más familiar (parece síncrono)

**¿Por qué páginas separadas en lugar de SPA (Single Page Application)?**
- Más simple de implementar
- URLs compartibles
- Funciona con el botón "Atrás" del navegador
- Cada página carga solo lo necesario

**¿Por qué Object.freeze() en CONFIG?**
- Previene modificaciones accidentales
- Constantes realmente constantes
- Seguridad adicional

### 10.3 Preguntas Frecuentes (Q&A)

**P: ¿Cómo se comunica el cliente con el servidor?**
R: A través de HTTP usando `fetch()`. Se envían peticiones JSON y se reciben respuesas JSON.

**P: ¿Qué pasa si el servidor está apagado?**
R: La petición HTTP falla después de 10 segundos (timeout), se muestra un toast de error y se oculta el loading.

**P: ¿Cómo se sincronizan múltiples clientes (Web + Windows Forms)?**
R: Ambos consultan la misma API REST. Cuando un cliente crea/modifica/elimina datos, el cambio se guarda en la base de datos. El otro cliente verá los cambios al recargar los datos.

**P: ¿Dónde se validan los datos?**
R: En dos lugares:
- Cliente (app.js): Validación básica antes de enviar
- Servidor (Java): Validación completa antes de guardar

**P: ¿Qué es el patrón maestro-detalle?**
R: Un producto (maestro) puede tener muchas cosechas (detalle). Es una relación uno-a-muchos. El servidor provee endpoints especiales para manejar esta relación.

**P: ¿Por qué se usa `?.` en algunos addEventListener?**
R: Es el operador de encadenamiento opcional. Si el elemento no existe (es null), no ejecuta la función y no da error. Útil porque no todas las páginas tienen todos los elementos.

```javascript
// Si btn-crear-producto no existe, no pasa nada
document.getElementById('btn-crear-producto')?.addEventListener(...)

// Sin ?., daría error si el elemento no existe
document.getElementById('btn-crear-producto').addEventListener(...) // Error!
```

**P: ¿Cómo funciona el sistema de navegación?**
R: Cada página tiene su propia URL. Al hacer clic en "Ver cosechas", se navega a maestro-detalle.html con un parámetro (?productoId=PROD001). Esa página lee el parámetro y automáticamente selecciona el producto.

### 10.4 Términos Técnicos para Dominar

| Término | Definición |
|---------|-----------|
| **API REST** | Interfaz de programación que usa HTTP para comunicarse |
| **JSON** | Formato de texto para intercambiar datos estructurados |
| **Async/Await** | Sintaxis para manejar operaciones asíncronas |
| **Promise** | Objeto que representa el resultado futuro de una operación |
| **DOM** | Document Object Model - Representación en memoria del HTML |
| **CRUD** | Create, Read, Update, Delete - Operaciones básicas |
| **Endpoint** | URL específica de la API (ej: /api/productos) |
| **Fetch** | Función de JavaScript para hacer peticiones HTTP |
| **Callback** | Función que se ejecuta después de otra |
| **Event Listener** | Función que escucha eventos (clics, submit, etc.) |
| **Query Parameter** | Parámetro en la URL (?key=value) |
| **Try/Catch** | Bloque para manejar errores |
| **Timeout** | Tiempo máximo de espera para una operación |
| **Loading Spinner** | Indicador visual de que algo está cargando |
| **Toast Notification** | Notificación pequeña que aparece temporalmente |

### 10.5 Demo para el Profesor (Script Sugerido)

```
1. INTRODUCCIÓN (1 minuto)
   "Este es un sistema web de gestión agropecuaria que consume una API REST
   desarrollada en Java Spring Boot. Está construido con JavaScript vanilla
   siguiendo una arquitectura modular de 4 capas."

2. MOSTRAR ARQUITECTURA (2 minutos)
   [Abrir config.js]
   "Aquí tenemos la configuración centralizada: URLs, endpoints, constantes,
   validaciones y mensajes. Todo congelado con Object.freeze() para prevenir
   modificaciones."

   [Abrir api.js]
   "Esta es nuestra capa de comunicación. Todas las peticiones HTTP pasan por
   el método request(), que maneja timeouts y errores automáticamente."

   [Abrir ui.js]
   "La capa de presentación manipula el DOM. Renderiza tablas, muestra/oculta
   formularios, y maneja notificaciones."

   [Abrir app.js]
   "Y el controlador coordina todo: eventos, validaciones, llamadas a la API,
   y actualizaciones de la UI."

3. DEMOSTRAR CRUD (3 minutos)
   [Abrir productos.html]
   "Voy a crear un producto nuevo."

   [Clic en Crear Producto]
   "El formulario se muestra con scroll suave."

   [Llenar formulario]
   "Si intento enviar datos inválidos..."
   [Enviar con campos vacíos]
   "...recibo una validación inmediata."

   [Llenar correctamente y enviar]
   "Al enviar, se muestra un loading, se hace la petición HTTP POST al servidor,
   y al recibir la respuesta, se actualiza la tabla automáticamente."

   [Abrir DevTools → Network]
   "Aquí pueden ver la petición POST con el payload JSON y la respuesta del servidor."

4. DEMOSTRAR MAESTRO-DETALLE (2 minutos)
   [Clic en "Ver Cosechas" de un producto]
   "Al hacer clic en Ver Cosechas, navegamos a maestro-detalle.html pasando
   el ID como parámetro URL."

   [Mostrar URL: maestro-detalle.html?productoId=PROD001]
   "La página lee este parámetro y automáticamente selecciona el producto,
   cargando sus cosechas y estadísticas mediante endpoints especializados."

   [Mostrar panel de cosechas]
   "Aquí vemos todas las cosechas del producto, con estadísticas calculadas
   por el servidor: total de cosechas, kg recolectados, promedio, etc."

5. DEMOSTRAR MANEJO DE ERRORES (1 minuto)
   [Apagar servidor]
   [Intentar listar productos]
   "Si el servidor está apagado, el timeout de 10 segundos previene esperas
   infinitas, y mostramos un error claro al usuario."

6. CONCLUSIÓN (1 minuto)
   "Este sistema demuestra una arquitectura cliente-servidor bien estructurada,
   con separación de responsabilidades, manejo robusto de errores, y una
   experiencia de usuario fluida. El código es mantenible, extensible, y
   fácil de entender gracias a su organización modular."
```

---

## RESUMEN FINAL

### Flujo de Datos Simplificado

```
Usuario → HTML → Event Listener (APP.js) → Validación (APP.js)
   ↓
UI.mostrarLoading()
   ↓
API.request() → HTTP → Servidor Java
   ↓
Respuesta JSON ← Servidor
   ↓
APP.js procesa respuesta
   ↓
UI.actualizarVista()
   ↓
UI.ocultarLoading()
   ↓
Usuario ve resultado
```

### Reglas de Oro

1. **CONFIG.js** → Solo configuración, nunca lógica
2. **API.js** → Solo comunicación HTTP, nunca manipulación de DOM
3. **UI.js** → Solo manipulación de DOM, nunca lógica de negocio
4. **APP.js** → Coordinación, validación, orquestación

5. Siempre usar **async/await** para operaciones asíncronas
6. Siempre usar **try/catch** para manejar errores
7. Siempre mostrar **loading** durante operaciones largas
8. Siempre validar datos **antes** de enviar al servidor
9. Siempre dar **feedback** al usuario (toasts, confirmaciones)
10. Siempre loguear errores en **consola** para debugging

---

**¡Éxito en tu presentación! 🚀**

Este documento cubre toda la lógica del sistema. Estúdialo sección por sección,
prueba los ejemplos en el código real, y estarás listo para explicar cualquier
aspecto del sistema al profesor.
