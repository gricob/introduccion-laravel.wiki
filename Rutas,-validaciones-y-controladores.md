En esta página se definen las rutas que usará la aplicación, explicando el funcionamiento básico de éstas en Laravel.

# Rutas

## Definiendo las rutas

La aplicación requiere de las rutas siguientes:

| Ruta       | Método | Descripción                                                                 |
|------------|--------|-----------------------------------------------------------------------------|
| /          | get    | Obtiene la página principal de la aplicación en la que se listan las tareas |
| /task      | post   | Crea una tarea nueva                                                        |
| /task/{id} | delete | Elimina una tarea                                                           |

Para crearlas, nos dirigimos al fichero _routes/web.php_. En él, se recogen las rutas de las peticiones web.
Eliminamos la ruta que aparece por defecto ya que la vamos a sustituir por nuestra página principal. En su lugar, escribimos lo siguiente:

```php
<?php

use Illuminate\Http\Request;

/**
 * Página principal de la aplicación
 */
Route::get('/', function () {
    //
});

/**
 * Crea una tarea nueva
 */
Route::post('/task', function (Request $request) {
    //
});

/**
 * Elimina una tarea
 */
Route::delete('/task/{id}', function ($id) {
    //
});
```

Como vemos, para crear una ruta en Laravel, basta con escribir `Route::metodo('ruta', function(){})`. Los parámetros se escriben entre llaves y se inyectan a la función de la ruta con el mismo nombre especificado dentro de las llaves. 
También vemos que hay funciones que reciben el objeto Request y otras que no. Esto se debe a que laravel nos permite inyectar el objeto cuando lo necesitemos simplemente especificando el tipo del parámetro.

## Mostrando vistas

## Creando la tarea

## Eliminando una tarea

# Controladores

Para mantener separadas las responsabilidades de los ficheros, podemos mover las funciones de las rutas a un controlador. Para esta aplicación, vamos a crear el controlador TaskController. Para ello, usamos el correspondiente comando de artisan:

```bash
php artisan make:controller TaskController
```

Ya con el controlador creado, creamos las tres funciones que corresponden a las diferentes rutas y su contenido. De este modo, el controlador queda del siguiente modo:

```php
<?php

namespace App\Http\Controllers;

use App\Task;
use Illuminate\Http\Request;

class TaskController extends Controller
{
    public function index()
    {
        $tasks = Task::orderBy('created_at', 'asc')->get();

        return view('tasks', [
            'tasks' => $tasks
        ]);
    }

    public function store(Request $request)
    {
        $validator = Validator::make($request->all(), [
            'name' => 'required|max:255',
        ]);
    
        if ($validator->fails()) {
            return redirect('/')
                ->withInput()
                ->withErrors($validator);
        }
    
        $task = new Task;
        $task->name = $request->name;
        $task->save();
    
        return redirect('/');
    }

    public function destroy($id)
    {
        Task::findOrFail($id)->delete();

        return redirect('/');
    }
}

```

