# Bandit Nivel 5 → Nivel 6

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit6**, ubicada en un archivo que cumple todas estas condiciones:

- Contiene texto legible (ASCII)
- Tiene un tamaño exacto de **33 bytes**
- Es propiedad del usuario **bandit7**
- Pertenece al grupo **bandit6**
- No es ejecutable

Este nivel aplica filtros avanzados con `find`.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit5

### Comandos utilizados:
- `cd`
- `find`
- `file`
- `cat`
- Redirecciones (`2>/dev/null`)
- Filtros por propiedad, grupo y tamaño

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit5** usando la contraseña del nivel anterior.

2. Siguiendo las pistas del nivel, inicié una búsqueda global filtrando por propietario, grupo y tamaño:

   ```bash
   find / -user bandit7 -group bandit6 -size 33c -print 2>/dev/null
   ```

### Explicación del comando:
- **`-user bandit7`** → archivos cuyo *dueño* es bandit7  
- **`-group bandit6`** → archivos pertenecientes al grupo bandit6  
- **`-size 33c`** → archivos de exactamente 33 bytes  
- **`2>/dev/null`** → oculta los mensajes “Permission denied” para no saturar la salida  

3. El comando devolvió la ruta:

```
/var/lib/dpkg/info/bandit7.password
```

4. Intenté leer el archivo directamente, pero dio *Permission denied*, lo cual es normal si no se usa cat.

5. Ingresé al directorio:

```bash
cd /var/lib/dpkg/info/
```

6. Luego leí el archivo con:

```bash
cat bandit7.password
```

7. El archivo mostró la contraseña del siguiente nivel.

---

## 🔹 Evidencia (capturas)

Las capturas mostraban:

- El comando `find` filtrando correctamente.  
- La detección del archivo `bandit7.password`.  
- El intento fallido de ejecutarlo directamente.  
- La lectura correcta con `cat`.  
- La contraseña revelada.

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- La contraseña está en un archivo con propiedades muy específicas.
- `find` permite buscar por múltiples criterios simultáneamente: propietario, grupo y tamaño.
- Muchos directorios del sistema requieren permisos elevados, por eso se usa `2>/dev/null` para ocultar errores.
- Una vez identificado el archivo, `cat` permite leerlo aunque esté protegido contra ejecución.

Esta técnica es típica en CTFs y ejercicios forenses para localizar archivos específicos dentro de grandes estructuras del sistema.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 7:**  
`morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj`

---

## 🔹 Dificultades encontradas

- Muchos errores de permisos, resueltos con `2>/dev/null`.  
- Entender por qué no se puede ejecutar un archivo directamente.  
- Identificar correctamente los filtros necesarios: usuario, grupo y tamaño exacto.

---

## 🔹 Aprendizajes clave

- Redirección del *error estándar* para limpiar la salida.  
- Búsquedas avanzadas con `find` usando varios criterios al mismo tiempo.  
- Diferencia entre ejecutar un archivo y visualizar su contenido con `cat`.  
- Ubicación típica de archivos del sistema en `/var/lib/dpkg/info/`.

