# Bandit Nivel 12 → Nivel 13

## 🔹 Título / Identificación
**Bandit Level 12 → Level 13 — Extracción desde hexdump y descompresión de múltiples capas**

## 🔹 Objetivo del nivel
El archivo `data.txt` contiene un **hexdump** de un archivo que ha sido comprimido repetidas veces usando distintos formatos.  
El objetivo es:

✔ Reconstruir el archivo original  
✔ Identificar cada formato comprimido  
✔ Descomprimir capa por capa  
✔ Obtener el archivo final que contiene la contraseña del Nivel 13  

---

## 🔹 Herramientas utilizadas
- **PuTTY**
- **xxd -r**
- **file**
- **gzip / gunzip**
- **bzip2**
- **tar**
- **mv, cp**
- Redirecciones (`>`, `<`)
- Directorios temporales: `/tmp/...`

---

## 🔹 Pasos realizados

### 1) Crear directorio temporal
```bash
mkdir /tmp/bandit12.fix
cd /tmp/bandit12.fix
```

### 2) Copiar el archivo original
```bash
cp ~/data.txt .
```

### 3) Reconstruir desde hexdump
```bash
xxd -r data.txt data.bin
```

### 4) Identificar tipo de archivo
```bash
file data.bin
# Resultado: gzip compressed data
```

### 5) Descomprimir capa por capa

#### GZIP → genera data1
```bash
gunzip -c data.bin > data1
```

#### BZIP2 → genera data2
```bash
file data1
bzip2 -d data1 > data2
```

#### GZIP → genera data2 descomprimido
```bash
mv data2 data2.gz
gzip -d data2.gz
```

#### TAR → extrae data5.bin
```bash
tar xf data2
```

#### TAR → extrae data6.bin
```bash
tar xf data5.bin
```

#### BZIP2 → genera data6
```bash
mv data6.bin data6.bz2
bzip2 -d data6.bz2
```

#### TAR → extrae data8.bin
```bash
tar xf data6
```

#### GZIP → genera data8 (texto ASCII)
```bash
mv data8.bin data8.gz
gzip -d data8.gz
```

### 6) Leer la capa final
```bash
cat data8
```

---

## 🔹 Evidencia (resultado de la sesión)

![captura](img/image.png)

---

## 🔹 Por qué funciona la solución
- `xxd -r` reconstruye exactamente el archivo binario original a partir del volcado hexadecimal.  
- `file` permite detectar automáticamente si el archivo es **gzip**, **bzip2**, **tar**, etc.  
- Las capas estaban comprimidas en el siguiente orden:

```
gzip → bzip2 → gzip → tar → tar → bzip2 → tar → gzip → ASCII
```

- Descomprimir en este orden revela secuencialmente los archivos ocultos.  
- El último archivo es un texto ASCII que contiene la contraseña.

---

## 🔹 Password para el siguiente nivel

📜 **Contraseña del Nivel 13:**  
`FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn`

---

## 🔹 Dificultades encontradas
- Algunos archivos dentro de los tars estaban vacíos.  
- `/tmp` restringía la visualización del contenido.  
- Se necesitó renombrar archivos varias veces para aplicar correctamente gzip o bzip2.  
- Orden estricto de descompresión para no romper la cadena.

---

## 🔹 Aprendizajes y reflexiones
- Reconstrucción desde hexdump usando `xxd -r`.  
- Identificación de archivos comprimidos con `file`.  
- Descompresión anidada y uso de herramientas GNU.  
- Importancia de usar `/tmp` para permisos de escritura.  
- Organización y disciplina en retos de manipulación binaria avanzados.
