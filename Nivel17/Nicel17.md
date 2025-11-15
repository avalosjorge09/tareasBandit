# Bandit Level 17 → Level 18

## a) Título / identificación del nivel
**Bandit Level 17 → Level 18**  
OverTheWire – Wargame: Bandit

## b) Objetivo del nivel
Identificar la contraseña del usuario **bandit18** comparando los archivos `passwords.old` y `passwords.new` ubicados en el home.  
El reto indica que **solo una línea fue modificada**, y esa línea contiene la contraseña del siguiente nivel.

## c) Herramientas utilizadas
- `ls` — listar archivos  
- `cat` — leer archivos  
- `diff` — comparar archivos línea por línea  
- `ssh` — acceso remoto al siguiente nivel  

## d) Pasos realizados

### 1. Listar archivos del directorio
```
ls
```

Salida:
```
passwords.new  passwords.old
```

### 2. Comparar archivos con diff
```
diff passwords.old passwords.new
```

Salida:
```
42c42
< BMIOFKM7CRSLI97voLp3TD80NAq5exxk
---
> x2gLTTjFwMOhQ8oWNbMN362QKxfRqG10
```

Interpretación:
- La línea con `<` corresponde al archivo **viejo**.
- La línea con `>` corresponde al archivo **nuevo**.
- El reto dice que la línea nueva contiene la contraseña del siguiente nivel.

### 3. Identificar la contraseña correcta
La línea marcada con `>` es la clave válida:

```
x2gLTTjFwMOhQ8oWNbMN362QKxfRqG10
```

### 4. Conexión al siguiente nivel
```
ssh bandit18@bandit.labs.overthewire.org -p 2220
```
Contraseña usada:
```
x2gLTTjFwMOhQ8oWNbMN362QKxfRqG10
```

## e) Capturas
*(Inserta aquí tus imágenes obtenidas del terminal en PuTTY)*

## f) Explicación técnica
El comando `diff` compara archivos línea por línea e indica las diferencias exactas.  
Como este nivel especifica que **solo una línea ha cambiado**, la salida de `diff` revela directamente cuál es la nueva contraseña.  
La línea marcada con `>` corresponde a la versión actualizada del archivo `passwords.new`, lo que confirma que contiene la contraseña del siguiente nivel.

## g) Contraseña obtenida
```
x2gLTTjFwMOhQ8oWNbMN362QKxfRqG10
```

## h) Dificultades encontradas
- Ninguna mayor; este nivel es directo si se usa `diff`.
- El formato del diff puede confundir si no se conoce que `<` es viejo y `>` es nuevo.

## i) Aprendizajes
- Uso de `diff` para comparar archivos.
- Comprender las diferencias entre versiones de archivos.
- Identificación rápida de líneas modificadas.
- Aplicación eficiente de herramientas Unix para resolución de retos CTF.
