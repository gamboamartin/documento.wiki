## inicializa_campos

La función `inicializa_campos` se encarga de inicializar ciertos campos en un registro, validando la existencia de identificadores clave, generando un código aleatorio y construyendo una descripción si no está presente. El retorno es siempre un array que representa el registro inicializado.


### Signatura

```php
final protected function inicializa_campos(array $registros): array
```
### Parámetros
- `$registros` (*array*):  Un arreglo asociativo que representa un registro. Este registro debe contener ciertos campos que serán validados y posiblemente inicializados.


### Retorna
- [Retorna un array de parámetros actualizado con el valor correspondiente a la clave especificada en `$data_init`.
- Si hay algún error, retorna un array con un mensaje de error indicando el problema encontrado.](array: Un arreglo que representa el registro actualizado con los campos inicializados. En caso de error, se retorna un array con un mensaje de error.)


### Explicación Detallada

* Validación de Identificadores Clave:
* * La función comienza validando la existencia y validez de ciertos identificadores clave en el registro (doc_tipo_documento_id y adm_seccion_id) mediante la función valida_ids de un objeto de validación.
* * Si la validación falla, se retorna un array con un mensaje de error.

* Generación de Código Aleatorio:
* * La función procede a generar un código aleatorio y lo asigna al campo codigo en el registro.
* * Si ocurre un error durante la generación del código, se retorna un array con un mensaje de error.

* Inicialización de Descripción:
* * Si el campo descripcion no está presente en el registro, la función lo inicializa concatenando los valores de doc_tipo_documento_id y adm_seccion_id, separados por un guion (-).

* Retorno del Registro Inicializado:
* * Si todas las operaciones son exitosas, la función retorna el registro actualizado con los campos codigo y descripcion inicializados.

* Posibles Errores
* * Error en la Validación de Identificadores: Si los campos clave doc_tipo_documento_id o adm_seccion_id no son válidos, la función retorna un array con un mensaje de error.
* * Error en la Generación de Código: Si ocurre un error al generar el código aleatorio, la función retorna un array con un mensaje de error.


### Ejemplos
```php
// Ejemplo 1: Inicializar un registro con todos los campos necesarios
$registro = [
    'doc_tipo_documento_id' => '123',
    'adm_seccion_id' => '456',
    // 'codigo' y 'descripcion' se inicializarán si no están presentes
];

$resultado = $this->inicializa_campos($registro);
if (!isset($resultado['error'])) {
    echo "Registro inicializado: " . print_r($resultado, true);
} else {
    echo "Error: " . $resultado['error'];
}

// Ejemplo 2: Manejo de error si los identificadores clave están ausentes
$registro = [
    'doc_tipo_documento_id' => '',
    'adm_seccion_id' => '',
];

$resultado = $this->inicializa_campos($registro);
if (isset($resultado['error'])) {
    echo "Error: " . $resultado['error']; // Salida: "Error validar registros"
}

```

### Código de la Función
```php
final protected function inicializa_campos(array $registros): array
    {
        $keys = array('doc_tipo_documento_id','adm_seccion_id');
        $valida = $this->validacion->valida_ids(keys: $keys,registro:  $registros);
        if (errores::$error) {
            return $this->error->error(mensaje: 'Error validar registros', data: $valida);
        }

        $registros['codigo'] = $this->get_codigo_aleatorio();
        if (errores::$error) {
            return $this->error->error(mensaje: 'Error generar codigo', data: $registros);
        }

        if(!isset($registros['descripcion'])){
            $descripcion = trim($registros['doc_tipo_documento_id']);
            $descripcion .= '-'.trim($registros['adm_seccion_id']);
            $registros['descripcion'] = $descripcion;
        }

        return $registros;
    }
```