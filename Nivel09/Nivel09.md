# Bandit Nivel 8 → Nivel 9

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit9**, almacenada en el archivo `data.txt`, el cual contiene muchas líneas repetidas.  
La contraseña es la **única línea** que ocurre exactamente una vez.

Este nivel enseña filtrado avanzado de texto y uso eficiente de pipes.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit8  

### Comandos utilizados:
- `strings`
- `grep`
- `sort`
- `uniq`
- Pipes (`|`)
- Expresiones regulares

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit8** utilizando la contraseña del nivel anterior.

2. Navegué al directorio del nivel:

   ```bash
   cd /home/bandit9
   ```

3. Verifiqué el archivo:

   ```bash
   ls -l data.txt
   ```

4. Observé que contiene miles de caracteres (ruido y datos repetidos).

5. Extraje texto legible con:

   ```bash
   strings data.txt
   ```

6. Filtré posibles candidatos con:

   ```bash
   strings data.txt | grep -E '=+'
   ```

7. Luego filtré solo cadenas alfanuméricas largas:

   ```bash
   strings data.txt | grep -E '=+' | grep -oE '[A-Za-z0-9]{20,}'
   ```

8. Apliqué sort + uniq para encontrar la única cadena no repetida:

   ```bash
   sort | uniq
   ```

9. El resultado final fue:

```
FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey
```

---

## 🔹 Evidencia (capturas)

Las capturas muestran:

- La navegación a `/home/bandit9`
- La inspección de `data.txt`
- El uso combinado de `strings`, `grep`, `sort`, `uniq`
- La contraseña final aislada correctamente

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- `data.txt` contiene ruido y texto repetido.
- `strings` extrae solo texto ASCII legible.
- `grep -oE '[A-Za-z0-9]{20,}'` detecta cadenas largas que podrían ser contraseñas.
- `sort` agrupa las líneas idénticas para que `uniq` funcione.
- `uniq` deja solo la línea única: **la contraseña real**.

Este enfoque es común en CTFs, análisis de datos y forense digital.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 10:**  
`FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey`

---

## 🔹 Dificultades encontradas

- Mucho ruido en el archivo.
- Necesidad de combinar herramientas de filtrado.
- `uniq` no funciona sin ordenar previamente.

---

## 🔹 Aprendizajes clave

- Uso avanzado de `grep` y regex.
- Pipelines eficientes para filtrar datasets.
- Ubicar valores únicos en archivos grandes.
- `strings` como herramienta esencial para procesar archivos mixtos.
