# Bandit Nivel 10 → Nivel 11

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit11**, ubicada en el archivo `data.txt`, cuyo contenido está cifrado usando **ROT13**.  
Aunque parece Base64, la pista correcta es que el texto encaja con patrones típicos de ROT13.

Este nivel enseña a reconocer cifrado ROT13 y usar `tr` para descifrarlo.

---

## 🔹 Herramientas utilizadas
- **PuTTY**
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit10  

### Comandos utilizados:
- `cat`
- `tr`
- Pipes (`|`)

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit10** usando la contraseña del nivel anterior.

2. Leí el archivo:

   ```bash
   cat data.txt
   ```

   El contenido se veía así:

   ```
   Gur cnffjbeq vf 7kL6ArUTrv5LxVtJfsSVdbbtaHGLw9D4
   ```

   La palabra **“Gur”** es una fuerte señal de ROT13, ya que ROT13("Gur") = **"The"**.

3. Para descifrar ROT13 usé:

   ```bash
   cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
   ```

4. El resultado fue:

   ```
   The password is 7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4
   ```

5. La contraseña es la cadena después de **The password is**.

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- El archivo no estaba codificado en Base64, sino en **ROT13**, un cifrado donde cada letra rota 13 posiciones.  
- `tr 'A-Za-z' 'N-ZA-Mn-za-m'` aplica ese desplazamiento tanto a mayúsculas como a minúsculas.  
- ROT13 es su propio inverso, por lo que aplicar esta transformación recupera el texto original.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 12:**  
`7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4`

---

## 🔹 Dificultades encontradas

- La descripción menciona Base64, lo cual puede confundir.  
- Identificar visualmente palabras típicas cifradas en ROT13 como *Gur*, *cnffjbeq*, etc.  
- Recordar la sintaxis correcta de los rangos en `tr`.

---

## 🔹 Aprendizajes clave

- Reconocer ROT13 a simple vista.  
- Usar `tr` para descifrar texto mediante mapeos de caracteres.  
- Verificar siempre el contenido antes de asumir un tipo de codificación.
