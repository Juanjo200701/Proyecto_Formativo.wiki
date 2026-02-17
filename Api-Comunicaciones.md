***documentación de endpoints(URL especifica de la API)***

***mensaje asíncronos***


1. Configuración del Backend (Laravel)
1. Creación de la API

# Se crearon rutas API en:

routes/api.php

Ejemplo:

Route::get('/usuarios', [UsuarioController::class, 'index']);
#  Controladores

Se crearon controladores para manejar la lógica.

Ejemplo:

public function index()
{
    return Usuario::all();
}

Laravel devuelve los datos en formato JSON, que React puede consumir.

#  Configuración CORS

Se habilitó CORS para permitir que React acceda a la API.

Archivo:

config/cors.php

Esto permite peticiones desde:

http://localhost:3000

(o el puerto donde corre React).

 # Configuración del Frontend (React)
- Consumo de la API

Se usaron peticiones HTTP con fetch o axios.

Ejemplo con fetch:

fetch("http://localhost:8000/api/usuarios")
  .then(res => res.json())
  .then(data => setUsuarios(data));
- Manejo de Estados

- Se guardan los datos en estados de React usando:

useState

useEffect

Ejemplo:

useEffect(() => {
  fetchUsuarios();
}, []);
 # Autenticación (Si se implementó)

Puede hacerse con:

Laravel Sanctum

JWT

Sesiones tradicionales

Laravel valida al usuario y React envía el token en cada petición.

 # Flujo de Comunicación

Usuario interactúa con React

React envía petición HTTP a Laravel

Laravel procesa la lógica

Laravel consulta la base de datos

Laravel devuelve respuesta JSON

React muestra los datos en pantalla

# Estructura Final
Frontend (React)
   ↓ HTTP / JSON
Backend API (Laravel)
   ↓
Base de Datos
 Ventajas de esta conexión

Separación clara entre frontend y backend

Escalable

Permite usar otros clientes (apps móviles, etc.)

Mejor mantenimiento del código