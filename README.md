Bandit 1 → 2

    Problema: El archivo de la contraseña tiene el nombre -. El sistema suele interpretar el guion inicial como el comienzo de un comando o flag, no como un archivo.

    Solución: Utilicé la ruta relativa ./- para especificar que me refería al archivo dentro del directorio actual, evitando que el shell se confundiera.

Bandit 2 → 3

    Problema: El archivo contenía espacios en su nombre (spaces in this filename), lo que rompe el comando cat si se usa de forma normal.

    Solución: Utilicé comillas dobles y la referencia de ruta ./ para asegurar que el sistema interpretara todo el texto como un único nombre de archivo.

Bandit 3 → 4

    Problema: No se visualizaba ningún archivo al listar el contenido del directorio inhere.

    Solución: Ejecuté el comando ls -a para mostrar archivos ocultos (aquellos que comienzan con un punto) y localicé el archivo .hidden.

Bandit 4 → 5

    Problema: El directorio contenía múltiples archivos, pero solo uno era legible por humanos (texto plano).

    Solución: Utilicé el comando file ./*. Este comando analiza el contenido de cada archivo y me indicó cuál era de tipo ASCII text, permitiéndome encontrar la clave rápidamente.

Bandit 5 → 6

    Problema: La contraseña estaba en un archivo con propiedades específicas: 1033 bytes, no ejecutable y legible por humanos, dentro de una estructura de carpetas profunda.

    Solución: Utilicé una búsqueda avanzada con find . -size 1033c ! -executable. Esto filtró automáticamente todos los archivos que no cumplían con el peso exacto.

Bandit 6 → 7

    Problema: El archivo estaba en algún lugar del servidor, no necesariamente en el home, y pertenecía a un usuario y grupo específicos.

    Solución: Ejecuté find / -user bandit7 -group bandit6 -size 33c 2>/dev/null. El 2>/dev/null fue clave para ocultar los errores de "permiso denegado" y ver solo el resultado correcto.

Bandit 7 → 8

    Problema: La contraseña se encontraba en un archivo gigante llamado data.txt junto a la palabra "millionth".

    Solución: Utilicé grep "millionth" data.txt. El comando filtró todo el ruido y devolvió únicamente la línea que contenía la clave.

Bandit 8 → 9

    Problema: La contraseña era la única línea que no se repetía en un archivo lleno de duplicados.

    Solución: Aprendí que el comando uniq solo funciona si las líneas iguales están juntas. Por ello, la solución fue canalizar los comandos: sort data.txt | uniq -u.

Bandit 9 → 10

    Problema: La contraseña estaba oculta dentro de un archivo binario (datos que no son texto).

    Solución: Utilicé el comando strings data.txt. Este comando extrae todas las secuencias de caracteres legibles dentro de un binario. Al buscar las que tenían varios símbolos =, localicé la clave.

Bandit 10 → 11

    Problema: El archivo contenía datos codificados en Base64.

    Solución: Utilicé el comando base64 -d data.txt para decodificar el contenido y revelar la contraseña en texto claro.
