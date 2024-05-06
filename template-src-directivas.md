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
