# Método `btn` - Clase `Directivas`

## Descripción

La función `btn` es un método en la clase `Directivas` definido en el archivo `directivas.php`. Este método se encarga de crear un botón en base a los parámetros provistos y validar ciertos datos necesarios para su correcta creación.

## Sintaxis

```php
final public function btn(array $ids_css, array $clases_css, array $extra_params, string $label, string $name, string $value, int $cols = 6 , string $style = 'info', string $type='button'): array|string
```

## Parámetros

- `$ids_css` (array): Arreglo que contiene los identificadores para la creación de estilos css aplicados al botón.

- `$clases_css` (array): Arreglo con las clases css que se asignarán al botón.

- `$extra_params` (array): Arreglo con entradas adicionales que se definirán como atributos de datos HTML en el botón.

- `$label` (string): Cadena de texto que representa la etiqueta que irá en el botón.

- `$name` (string): Cadena que define el nombre del botón.

- `$value` (string): Cadena que define el valor del botón.

- `$cols` (int, opcional): Un entero que determina el número de columnas que ocupará el botón en un grid de bootstrap. Por defecto, es 6.

- `$style` (string, opcional): Una cadena que determinará la clase de estilo bootstrap a aplicar en el botón. Por defecto, es 'info'.

- `$type` (string, opcional): Una cadena que especifica el tipo de botón. Los valores pueden ser 'button', 'submit' o 'reset'. Por defecto, es 'button'.

## Retorno

- `array`: Retorna un array si hay un error en la validación de los datos.

- `string`: Retorna una cadena que es el código HTML del botón.

## Ejemplo de Uso

```php
$directivas = new Directivas();
$buttonHTML = $directivas->btn(['btnID'], ['btnClass'], ['extra' => 'params'], 'MyButton', 'myButton', 'myValue');

echo $buttonHTML;
```

En este ejemplo, creará un botón con el nombre y valor 'myButton' y 'myValue' respectivamente, con la etiqueta 'MyButton', las ID de CSS y las clases CSS están definidas en los arreglos provistos, lo mismo con los parámetros extras. El resultado será un string con el código HTML del botón.

# Método `valida_btn_next` - Clase `Directivas`

## Descripción

La función `valida_btn_next` pertenece a la clase `Directivas` y está definida en el archivo `directivas.php`. Esta función valida un botón de navegación de formulario (next) chequeando los parámetros `$label`, `$style`, `$type`, `$value`, y verificando que no sean cadenas de texto vacías.

## Sintaxis

```php
final public function valida_btn_next(string $label, string $style, string $type, string $value): true|array
```

## Parámetros

- `$label` (string): Cadena de texto que representa la etiqueta del botón que necesita ser verificada para asegurarse que no esté vacía.

- `$style` (string): Cadena de texto que denota el estilo del botón `next`. Se verifica para asegurarse que no esté vacío.

- `$type` (string): Cadena que indica el tipo de botón `next`. Se verifica para asegurarse que no esté vacía.

- `$value` (string): Cadena de texto que representa el valor del botón que también requiere ser verificado para asegurarse que no esté vacío.

## Retorno

- `true`: Retorna `true` si todas las cadenas, `$label`, `$style`, `$type` y `$value`, no están vacías.

- `array`: Retorna un array si alguna o todas las cadenas están vacías. Este array contendrá mensajes de error.

## Ejemplo de Uso

```php
$directivas = new Directivas();
$resultado = $directivas->valida_btn_next('NextButton', 'btn-default', 'submit', 'next');

if ($resultado === true) {
    echo "Los datos ingresados son válidos.";
} else {
    echo "Error: " . implode(", ", $resultado);
}
```

En este ejemplo, se están verificando las cadenas 'NextButton', 'btn-default', 'submit' y 'next' con el método `valida_btn_next` del objeto `$directivas`. Si ninguna de las cadenas está vacía, se imprimirá el mensaje "Los datos ingresados son válidos.". En caso de que alguna cadena esté vacía, se imprimirá el mensaje "Error: " seguido de los mensajes de error retornados por la función.

# Método `valida_data_base` – Clase `Directivas`

## Descripción

La función `valida_data_base` pertenece a la clase `Directivas` localizada en el archivo `directivas.php`. Esta función se encarga de verificar que los parámetros `$label` y `$value` no sean cadenas de texto vacías.

## Sintaxis

```php
final public function valida_data_base(string $label, string $value): true|array
```

## Parámetros

- `$label` (string): Cadena de texto que necesita ser verificada para asegurarse que no esté vacía.

- `$value` (string): Cadena de texto que también requiere de verificación para asegurar que no esté vacía.

## Retorno

- `true`: Retorna `true` si ambas cadenas, `$label` y `$value`, no son cadenas vacías.

- `array`: Retorna un array si alguna o ambas cadenas son vacías. Este array contendrá mensajes de error.

## Ejemplo de Uso

```php
$directivas = new Directivas();
$resultado = $directivas->valida_data_base('Nombre', 'JohnDoe');

if ($resultado === true) {
    echo "Los datos ingresados son válidos.";
} else {
    echo "Error: " . implode(", ", $resultado);
}
```

En este ejemplo, se están verificando las cadenas 'Nombre' y 'JohnDoe' con el método `valida_data_base` del objeto `$directivas`. Si ninguna de las cadenas es vacía, se imprimirá el mensaje "Los datos ingresados son válidos.". En caso de que alguna cadena sea vacía, se imprimirá el mensaje "Error: " seguido de los mensajes de error retornados por la función.

# Método `valida_data_label` - Clase `Directivas`

Método para validar si el nombre y el lugar de reserva proporcionados no están vacíos.

### Parámetros

- `$name` (string): El nombre a validar. La cadena no debe ser vacía después de haber sido recortada.
- `$place_holder` (string): El marcador de posición a validar. La cadena no debe estar vacía después de haber sido recortada.

### Retorno

- `true|array`: True si ambas entradas son válidas, de lo contrario, se devuelve un conjunto de información de error.

### Notas

Este método final está disponible desde la versión 15.1.0.

### Ejemplo de uso

```php

final public function valida_data_label(string $name, string $place_holder): true|array
    {

        $name = trim($name);
        if($name === ''){
            return $this->error->error(mensaje: 'Error $name debe tener info', data: $name, es_final: true);
        }
        $place_holder = trim($place_holder);
        if($place_holder === ''){
            return $this->error->error(mensaje: 'Error $place_holder debe tener info', data: $place_holder,
                es_final: true);
        }
        return true;
    }

<?php
$resultado = $objeto->valida_data_label('Nombre Ejemplo', 'Lugar Ejemplo');
if ($resultado === true) {
    echo 'Los datos son válidos.';
} else {
    echo 'Se encontraron errores:';
    print_r($resultado);
}
?>
```
