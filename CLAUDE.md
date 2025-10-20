# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a web-based agricultural management system client built with vanilla HTML/CSS/JavaScript. It's part of a distributed system for the Universidad de Ibagué's "Desarrollo de Aplicaciones Empresariales" course. The web client consumes a REST API (Spring Boot) running on port 8081 and manages agricultural products (maestro) and their harvests (detalle) in a master-detail relationship.

## Development Commands

### Running the Application

**Option 1: Using Python (Recommended)**
```bash
python -m http.server 8080
```
Then open `http://localhost:8080`

**Option 2: Using Node.js**
```bash
npx http-server -p 8080
```

**Option 3: Using PHP**
```bash
php -S localhost:8080
```

**Important**: Do NOT open `index.html` directly in the browser as this will cause CORS issues. Always use a local server.

### Backend Server

The REST API server must be running on `http://localhost:8081/api`. To start the backend:
```bash
cd ../servidor
mvn spring-boot:run
```

## Architecture

### Modular JavaScript Structure

The application follows a strict separation of concerns with four main modules loaded in order:

1. **`js/config.js`** - Global configuration (frozen objects)
   - API base URL and endpoints
   - Application constants (types, qualities, validations)
   - System messages
   - ALL configuration must go here, never hardcoded elsewhere

2. **`js/api.js`** - HTTP communication layer
   - All API calls use the `API.request()` method with timeout handling
   - Wraps fetch API with error handling and JSON parsing
   - Contains methods for both standard CRUD and master-detail endpoints
   - Utility methods for date/number formatting

3. **`js/ui.js`** - DOM manipulation and rendering
   - Manages UI state (`UI.state` object)
   - Handles form display/hiding, table rendering, modals, toasts
   - NO business logic - only presentation
   - All dynamic content rendering happens here

4. **`js/app.js`** - Application controller and business logic
   - Event listener configuration
   - Data validation
   - Orchestrates API calls and UI updates
   - Initializes on DOMContentLoaded

### Master-Detail Pattern

This is the **CRITICAL** feature of the application:

- **Master**: Products (`/api/productos`)
- **Detail**: Harvests (`/api/cosechas`)
- **Relationship**: Products have multiple harvests

Special master-detail endpoints:
- `GET /api/productos/{productoId}/cosechas` - Get all harvests for a product
- `POST /api/productos/{productoId}/cosechas` - Create harvest for product
- `GET /api/productos/{productoId}/cosechas/{cosechaId}` - Get specific harvest
- `PUT /api/productos/{productoId}/cosechas/{cosechaId}` - Update harvest
- `DELETE /api/productos/{productoId}/cosechas/{cosechaId}` - Delete harvest
- `GET /api/productos/{productoId}/cosechas/estadisticas` - Product statistics

The master-detail view (`section-maestro-detalle`) displays:
- Left panel: Product list (master)
- Right panel: Selected product details + its harvests (detail)

## Key Implementation Details

### State Management

The application uses a simple state object in `UI.state`:
- `productoSeleccionadoMaestro` - Currently selected product ID in master-detail view
- `modoEdicion` - Boolean for create vs edit mode
- `idEdicion` - ID of item being edited
- `tipoFormulario` - 'producto' or 'cosecha'

### API Response Format

All API responses follow this structure:
```javascript
{
  "data": [...],  // or single object
  "message": "Success message"
}
```

Access the actual data with `response.data`.

### Date Handling

- Dates are stored in ISO format on the server
- Input fields use `datetime-local` type
- `API.formatearFechaParaAPI()` converts to ISO format for sending
- `API.formatearFechaDesdeAPI()` formats for display (DD/MM/YYYY HH:mm)
- **Important**: When loading dates into datetime-local inputs, adjust for timezone offset (see `ui.js:128-130`)

### Form Workflows

1. Forms are hidden by default (`.hidden` class)
2. Clicking "Create" shows form in create mode
3. Clicking "Edit" loads data and shows form in edit mode
4. Forms have three buttons: Submit (Guardar), Clear (Limpiar), Cancel (Cancelar)
5. On successful save, form hides and table refreshes

### Error Handling

- All API calls wrapped in try-catch
- Loading modal shown during operations (`UI.mostrarLoading()` / `UI.ocultarLoading()`)
- Toast notifications for user feedback (success/error/warning/info)
- Confirmation modal for destructive operations (deletes)
- Network timeout set to 10 seconds (CONFIG.REQUEST_TIMEOUT)

## Common Patterns

### Adding a New Field

1. Update `CONFIG` in `config.js` if it's a dropdown option
2. Add input/select to form in `index.html`
3. Update `UI.llenarFormulario()` to populate the field
4. Update `UI.obtenerDatosFormulario()` to extract the value
5. Update validation in `APP.validarDatos___()` if required

### Adding a New API Endpoint

1. Add endpoint path to `CONFIG.ENDPOINTS` in `config.js`
2. Create method in `API` object in `api.js`
3. Call from appropriate controller method in `app.js`

### Adding a New Section

1. Create section in `index.html` with `id="section-{name}"` and class `section`
2. Add navigation tab with `data-section="{name}"`
3. Navigation is handled automatically by existing event listeners

## Configuration

To change the API server URL, edit `js/config.js`:
```javascript
const CONFIG = {
    API_BASE_URL: 'http://localhost:8081/api',  // Change here
    // ...
};
```

All other configuration (types, qualities, validations, messages) is also in this file.

## Important Notes

- **NO npm/build process** - This is vanilla JavaScript, loaded via script tags
- **Module pattern** - Code is organized in global objects (CONFIG, API, UI, APP)
- **ES6+ features** - Uses async/await, arrow functions, template literals
- **Frozen configuration** - CONFIG objects are frozen with `Object.freeze()`
- **Sequential script loading** - config.js → api.js → ui.js → app.js (order matters!)
- **Master-detail is bidirectional** - Can view harvests from product list OR from master-detail view
- **Two ways to create harvests** - Standard endpoint (`/api/cosechas`) or master-detail endpoint (`/api/productos/{id}/cosechas`)

## Academic Context

This is a university project demonstrating:
- Client-server architecture
- REST API consumption
- Master-detail relationships
- CRUD operations
- Multiple client interoperability (this web client + a C# Windows Forms client)
- Clean separation of concerns (config/api/ui/app layers)
