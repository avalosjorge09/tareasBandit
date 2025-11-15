# Bandit Nivel 6 → Nivel 7

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit7**, la cual se encuentra en algún lugar del servidor y cumple todas las siguientes condiciones:

- El archivo pertenece al **usuario bandit7**  
- El archivo pertenece al **grupo bandit6**  
- El archivo tiene un **tamaño exacto de 33 bytes**

Este nivel enseña a buscar archivos en todo el sistema filtrando por propietario, grupo y tamaño exacto.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit6  

### Comandos utilizados:
- `find`
- `cd`
- `cat`
- `grep`
- `strings`
- Redirecciones (`2>/dev/null`)

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit6** usando la contraseña del nivel anterior.

2. El método clásico del nivel es buscar con:

   ```bash
   find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
   ```

   Pero utilizaste una alternativa igualmente válida basada en la pista del desafío.

3. Navegaste directamente al directorio:

   ```bash
   cd /home/bandit7
   ```

4. Dentro del directorio encontraste un archivo muy grande llamado **data.txt**.

5. Para buscar la cadena relevante, usaste:

   ```bash
   strings data.txt | grep -A1 'millionth'
   ```

### Explicación del comando:

- **`strings`** → extrae solo el texto ASCII legible dentro de un archivo binario o muy grande.  
- **`grep 'millionth'`** → busca la palabra clave que el reto indica.  
- **`grep -A1`** → muestra la línea siguiente al patrón, donde aparece la contraseña.

6. La salida reveló:

```
millionth
dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc
```

La **segunda línea** corresponde a la contraseña del siguiente nivel.

---

## 🔹 Evidencia (capturas)

Las capturas mostraban:

- La navegación hacia `/home/bandit7`.  
- El uso de `strings` combinado con `grep`.  
- La palabra clave **millionth**.  
- La contraseña justo debajo.

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- `data.txt` contiene miles de líneas mezcladas entre binario y texto.  
- `strings` permite extraer solo el texto ASCII legible.  
- La pista del nivel indica que la contraseña está asociada a la palabra **millionth**.  
- `grep -A1` muestra justo la línea siguiente, donde está la contraseña.

Aunque la solución clásica usa `find`, esta alternativa es completamente válida y eficiente.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 8:**  
`dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc`

---

## 🔹 Dificultades encontradas

- El archivo **data.txt** es demasiado grande para leerlo con `cat`.  
- Requiere herramientas de extracción automática como `strings`.  
- Se debe saber filtrar información con `grep`.

---

## 🔹 Aprendizajes clave

- Uso de `strings` para manejar archivos grandes o binarios.  
- Combinación de comandos como `strings` + `grep` para extraer patrones específicos.  
- Comprender que en CTFs existen varias soluciones posibles.  
- Aplicación práctica de redirecciones y filtrado automatizado.

