# API Usage

Ejemplos de uso del módulo `js/api.js`:

GET /items
```js
import api from '../js/api.js';
api.get('/items').then(data => console.log(data));
```

POST /items
```js
api.post('/items', {name: 'Nuevo'}).then(res => console.log(res));
```

Actualiza `js/config.js` con la URL real del backend.
