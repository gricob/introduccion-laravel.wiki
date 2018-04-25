En este apartado vamos a crear el modelo y la migración correspondiente que definirá la tabla _tasks_ de la base de datos. Para ello, lanzamos el comando artisan siguiente:

```bash
php artisan make:model Task -m
```

Con esto, el comando generará una clase _Task_ con el modelo eloquent que representa las tareas. Podemos encontrar dicha clase en la ruta `app/Task.php`. Al pasarle la opción _-m_ al comando, además del modelo, nos creará el fichero de migración para crear la tabla correspondiente de la base de datos. Vamos a ver en detalle estos dos ficheros.

# Modelo

```php
<?php
// app/Task.php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Task extends Model
{
    //
}

```

Como vemos, la clase Task es muy simple. Simplemente extiende la clase Model de Eloquent. Por defecto, Laravel usa el nombre de la clase para el nombre de la tabla, siendo éste el plural de la clase, como veremos en el apartado [migración](#migración). En cuanto a la clave primaria, Laravel considera por defecto la columna _id_ como primaria. Tanto el nombre de la tabla como la columna de la clave primaria se pueden sobreescribir escribiendo el valor deseado en las propiedades correspondientes de la clase Task. Por ejemplo, si quisiesemos llamar a la tabla _tareas_ y que la clave primaria fuese _id_tarea_, deberíamos añadir lo siguiente a la clase:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Task extends Model
{
    //Especifica que la tabla tareas es la correspondiente al modelo
    protected $table = 'tareas';

    //Especifica que la columna id_tarea es la correspondiente a la PK
    protected $primaryKey = 'id_tarea';
}
```

Para este ejemplo, mantendremos la nomenclatura que usa Laravel. Por lo tanto, no sobrescribiremos éstas propiedades.

# Migración
Las migraciones nos permiten llevar un control de versiones de las tablas de la base de datos. La migración generada por el comando comentado anteriormente, nos genera una migración de tipo creación de tabla. En ella se define la estructura de la tabla como vemos a continuación:

```php
<?php
// database/migrations/xxxx_xx_xx_xxxxxx_create_tasks_table.php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateTasksTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('tasks', function (Blueprint $table) {
            $table->increments('id');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('tasks');
    }
}
```

Las migraciones se componen de dos funciones: up y down.

* **up** 
    * Se llama cuando se lanza el comando artisan para migrar la base de datos.
    * Se especifican las modificaciones que se van a crear en la base de datos.
* **down**
    * Se llama cuando se lanza el comando artisan que hace un rollback de la base de datos.
    * Se especifican las modificaciones necesarias para dejar la base de datos tal y como estaba antes de llamar a la función _up_

## Añadiendo campos

Por defecto, Laravel especifica lo siguiente para la tabla:

* ```$table->increments('id');``` 
    * Añade el campo _id_
    * Hace el campo _id_ auto_increment
* ```$table->timestamps();```
    * Añade el campo _created_at_ de tipo timestamp
    * Añade el campo _updated_at_ de tipo timestamp

Los campos creados por la función timestamps, los gestiona automáticamente la clase Model de eloquent.

Para esta aplicación, necesitamos añadir un campo que defina la tarea en sí. A este campo lo llamaremos _name_ y para añadirlo debemos añadir la función ```$table->string('name');```. Como el nombre indica, crea una columna de tipo string (varchar 255 en mysql) con el nombre _name_. Podéis encontrar los diferentes tipos de columna que permite crear Laravel en [éste](https://laravel.com/docs/5.6/migrations#creating-columns) enlace.

# Base de datos

Para este bloque, es necesario crear una base de datos. En este caso, la hemos llamado _introduccion-laravel_.

## Configuración

Una vez tengamos la base de datos creada, debemos configurarla en el fichero de entorno _.env_. El bloque que nos interesa de dicho fichero es el siguiente:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=introduccion-laravel
DB_USERNAME=homestead
DB_PASSWORD=secret
```

En él, se especifican los valores necesarios para poder conectar con la base de datos. Estos datos se usan en el fichero de configuración _config/database.php_. En él, encontramos las diferentes conexiones. Como vemos, nosotros estamos usando _mysql_. Sin embargo, podríamos usar cualquier otra ya que Laravel soporta varios tipos de base de datos.

## Migración

Para crear la tabla que hemos definido en la migración del modelo _Task_, lanzamos el comando siguiente:

```bash
php artisan migrate
```
Si el comando se ha ejecutado satisfactoriamente, veremos algo así en el terminal.

```
Migration table created successfully.
Migrating: 2014_10_12_000000_create_users_table
Migrated:  2014_10_12_000000_create_users_table
Migrating: 2014_10_12_100000_create_password_resets_table
Migrated:  2014_10_12_100000_create_password_resets_table
Migrating: 2018_04_25_155930_create_tasks_table
Migrated:  2018_04_25_155930_create_tasks_table
```

Como veis, se han creado 4 tablas: migrations, users, password_resets y tasks. 
La tabla _migrations_ se encarga de gestionar la versión en la que se encuentra la base de datos.
Las tablas _users_ y _password_resets_, son tablas que vienen definidas por defecto en Laravel y que podemos modificar libremente modificando sus ficheros de migración.
Por último, la tabla _task_ es la que hemos definido nosotros en este apartado.
