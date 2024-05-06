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
