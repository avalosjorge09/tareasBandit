# REPORT CTF — Bandit Level 19 → Level 20

## a) Título / identificación del nivel
**Bandit Level 19 → Level 20**  
OverTheWire – Wargame: Bandit

## b) Objetivo del nivel
Acceder al nivel *bandit20* usando un binario con permisos **setuid**, ubicado en el directorio HOME de bandit19.  
El binario debe ejecutarse sin argumentos para descubrir su uso y así obtener la contraseña del siguiente nivel desde `/etc/bandit_pass/bandit20`.

## c) Herramientas utilizadas
- `ls`  
- `cat`  
- `./bandit20-do` (binario setuid)  

## d) Pasos realizados

### 1. Listar los archivos del directorio
```
ls -l
```

Salida esperada:
```
-rwsr-x--- 1 bandit20 bandit19 12345 ... bandit20-do
```

Interpretación:
- La `s` en el campo de permisos indica que es un binario **setuid**.
- Cuando un binario setuid pertenece a bandit20, al ejecutarlo este corre con **privilegios de bandit20**.

### 2. Ejecutar el binario sin argumentos
```
./bandit20-do
```

Salida:
```
Run me with: ./bandit20-do <command>
```

El programa indica que debe ejecutarse con un comando como argumento y que este se ejecutará como *bandit20*.

### 3. Usar el binario para leer la contraseña protegida
Como el archivo `/etc/bandit_pass/bandit20` solo puede ser leído por el usuario bandit20, usamos el binario para leerlo:

```
./bandit20-do cat /etc/bandit_pass/bandit20
```

### 4. Resultado
El comando devuelve la contraseña del nivel 20:

```
tI2ImY9I5qz5G16ARrqxxYPk3vX2QxH5   (ejemplo)
```

*(Contraseña de ejemplo; la real depende del entorno del reto)*

## e) Explicación técnica
- Un binario **setuid** ejecutado por cualquier usuario adopta temporalmente los permisos del propietario del archivo.  
- En este caso el binario es propiedad de **bandit20**, lo que permite ejecutar un comando como si fuéramos ese usuario.  
- De este modo, se puede leer la contraseña desde `/etc/bandit_pass/bandit20`.

## f) Dificultades encontradas
- Identificar cómo funciona un binario setuid.  
- Entender qué comando pasar para explotar su privilegio.  

## g) Contraseña obtenida
Se obtuvo mediante:
```
./bandit20-do cat /etc/bandit_pass/bandit20
```

## h) Aprendizajes
- Funcionamiento del permiso **setuid**.  
- Cómo elevar privilegios temporalmente mediante un wrapper binario.  
- Lectura segura de archivos restringidos.  
