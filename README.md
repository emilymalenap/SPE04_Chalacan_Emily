# Práctica SPE04: Memoria Compartida POSIX (IPC)
- Asignatura: Sistemas Operativos
- Fecha: Diciembre 2026
## Descripción
Comunicación entre dos procesos independientes en C mediante memoria compartida POSIX sin mutex ni semáforos.
## Archivos
- `comun.h`: archivo de cabecera compartido que define el nombre del segmento (`NOMBRE_SHM`), el tamaño máximo del texto (`TAM_MSG = 256`) y la estructura `DatosCompartidos`.
- `emisor.c`: crea el segmento, envia el mensaje, espera la respuesta y elimina el segmento al terminar.
- `receptor.c`: abre el segmento creado por el emisor, espera el mensaje, lo procesa y devuelve la respuesta. 
## Modificación realizada (Opción B)
Se modificó únicamente el bloque de procesamiento en `receptor.c`. Esta opción sugiere los siguientes cambios: cuenta vocales y devuelve el texto en mayúsculas.
## Compilación
```bash
gcc -Wall -Wextra emisor.c -o emisor -lrt
gcc -Wall -Wextra receptor.c -o receptor -lrt
```
La bandera `-lrt` se agrega para enlazar correctamente las funciones `shm_open` y `shm_unlink`.
## Ejecución (en dos terminales)
1. Terminal 1: ejecutar `./emisor` y escribir un mensaje (ejemplo: `hola linux`).
2. Terminal 2 (opcional): ejecutar `ls -la /dev/shm` para comprobar que existe `ipc_practica_clase`.
3. Terminal 2: ejecutar `./receptor`.
4. Resultado esperado para `hola linux`: `"Vocales: 4 | HOLA LINUX"`.
5. Verificar al final con `ls -la /dev/shm` que el segmento fue eliminado.
