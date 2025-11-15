# Bandit Nivel 7 → Nivel 8

## 🔹 Objetivo
Encontrar la contraseña del usuario **bandit8**, almacenada dentro del archivo `data.txt`, junto a la palabra **millionth**.  
Este nivel enseña a identificar patrones únicos en archivos grandes usando herramientas de búsqueda y filtrado.

---

## 🔹 Herramientas utilizadas
- **PuTTY** (cliente SSH)
- **Servidor:** bandit.labs.overthewire.org  
- **Puerto:** 2220  
- **Usuario:** bandit7  

### Comandos utilizados:
- `sort`
- `uniq`
- Pipes (`|`)
- `cat` (opcional)

---

## 🔹 Pasos ejecutados

1. Inicié sesión como **bandit7** utilizando la contraseña del nivel anterior.

2. Verifiqué el archivo indicado por el enunciado: `data.txt`, el cual contiene miles de líneas con cadenas repetidas.

3. De acuerdo al reto, la contraseña es **la única línea que aparece una sola vez**, mientras que todas las demás se repiten.

4. Para encontrarla, ejecuté:

   ```bash
   sort data.txt | uniq -u
   ```

### Explicación del comando:
- **`sort data.txt`** → agrupa las líneas idénticas consecutivamente.  
- **`uniq -u`** → muestra únicamente las líneas que aparecen una sola vez.  

5. El comando devolvió la siguiente línea única:

```
4CKMh1JI9lbUIZZPXDqGanal4xvAg0JM
```

Esta corresponde a la contraseña del siguiente nivel.

---

## 🔹 Evidencia (capturas)

Las capturas mostraban:

- La ejecución de `sort data.txt | uniq -u`.  
- El resultado final con la única cadena distinta.  
- La contraseña impresa correctamente.

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona

- `data.txt` contiene miles de líneas repetidas.  
- La contraseña es el **único valor no repetido** en el archivo.  
- `sort` agrupa las líneas repetidas.  
- `uniq -u` filtra únicamente la línea que aparece una sola vez.  

Este método es ideal para detectar valores únicos entre grandes volúmenes de datos.

---

## 🔹 Password obtenido para el siguiente nivel

📜 **Contraseña para Bandit 9:**  
`4CKMh1JI9lbUIZZPXDqGanal4xvAg0JM`

---

## 🔹 Dificultades encontradas

- Leer el archivo con `cat` no sirve debido al enorme número de líneas.  
- Es necesario comprender por qué `uniq` NO funciona bien sin `sort`.  
- Identificar correctamente que la contraseña es el único valor no repetido.

---

## 🔹 Aprendizajes clave

- Uso práctico de `sort` y `uniq` para analizar archivos grandes.  
- Identificación de patrones únicos en datasets ruidosos.  
- Trabajo eficiente con pipelines en Linux.  
