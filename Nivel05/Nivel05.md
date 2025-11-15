# Bandit Nivel 4 → Nivel 5

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit5**, almacenada en el único archivo legible por humanos dentro del directorio **inhere**.

Este nivel contiene múltiples archivos “basura” con contenido binario, por lo que es necesario identificar cuál de ellos contiene texto ASCII válido.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH para Windows)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit4  

### Comandos utilizados:
- `cd`
- `find`
- `file`
- `cat`
- Redirección y pipes (`|`)

---

## 🔹 Pasos ejecutados

1. Accedí como **bandit4** usando la contraseña del nivel anterior.

2. Entré al directorio solicitado:

   ```bash
   cd inhere
   ```

3. El directorio contiene múltiples subcarpetas con una gran cantidad de archivos.  
   Para identificar el único archivo legible, utilicé una combinación de `find` + `file`:

   ```bash
   find . -type f -size 1033c ! -perm /111 -exec file {} \; -print
   ```

### 🔍 Explicación de flags utilizados:
- **`-type f`** → busca únicamente archivos regulares  
- **`-size 1033c`** → archivos de *exactamente* 1033 bytes  
- **`! -perm /111`** → excluye archivos ejecutables  
- **`-exec file {} \;`** → analiza el tipo de cada archivo  
- **`-print`** → muestra la ruta del archivo encontrado  

4. El comando reveló que el archivo:

```
./maybehere07/.file2
```

era **ASCII text**, por lo que es el archivo correcto.

5. Leí el archivo con:

```bash
cat ./maybehere07/.file2
```

6. El contenido mostró la contraseña del siguiente nivel.

---

## 🔹 Evidencia (capturas)

Las imágenes muestran:

- La ejecución del comando `find` con filtros.  
- La detección del archivo ASCII correcto.  
- El uso de `cat` sobre `.file2`.  
- La contraseña revelada.

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- Hay decenas de archivos binarios, por lo que revisarlos manualmente no es práctico.  
- `file` identifica si un archivo contiene **texto ASCII** o **datos binarios**.  
- Al combinarlo con `find`, se pueden filtrar archivos por tamaño, permisos y tipo, siguiendo las pistas del nivel.  
- Una vez hallado el archivo legible, `cat` permite mostrar su contenido.

Este enfoque combina técnicas de búsqueda, filtrado y análisis de archivos, muy útiles en CTF y análisis forense básico.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 6:**  
`HWasnPhtq9AVKe0dmk45nxy20cvUa6EG`

---

## 🔹 Dificultades encontradas

- Identificar el archivo correcto entre decenas de archivos falsos.  
- Usar correctamente la sintaxis de `find` con múltiples restricciones.  
- Evitar archivos ejecutables o tamaños incorrectos.

---

## 🔹 Aprendizajes clave

- Uso avanzado de `find` con filtros de tamaño, permisos y tipo de archivo.  
- Uso de `file` para determinar el contenido de un archivo.  
- Cómo automatizar búsquedas complejas para evitar revisiones manuales.  
- Importancia de combinar comandos con pipes y `-exec`.

