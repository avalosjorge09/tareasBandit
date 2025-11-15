# REPORT CTF — Bandit Level 18 → Level 19

## a) Título / identificación del nivel
**Bandit Level 18 → Level 19**  
OverTheWire – Wargame: Bandit

## b) Objetivo del nivel
El archivo que contiene la contraseña del siguiente nivel se llama **readme** y está ubicado en el home del usuario *bandit18*.  
Sin embargo, el archivo **.bashrc** ha sido modificado para cerrar la sesión automáticamente cada vez que el usuario se conecta por SSH, impidiendo leer el archivo de manera normal.

El objetivo es **evitar que .bashrc se ejecute** y leer el archivo *readme* para obtener la contraseña del nivel 19.

## c) Herramientas utilizadas
- `ssh`  
- `ls`  
- `cat`  

## d) Pasos realizados

### 1. Evitar la ejecución del .bashrc
Para evitar que `.bashrc` se ejecute y cierre la sesión automáticamente, se usa la opción `-t` y ejecutamos un comando directamente:

```
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

Explicación:
- Al ejecutar un comando directamente después de la conexión SSH, **no se carga el shell interactivo**, por lo tanto **no se ejecuta .bashrc**.
- Esto permite leer el archivo *readme* sin que nos expulse.

### 2. Resultado
El comando imprime directamente la contraseña del nivel 19:

```
IueksS7Ubh8U2uCmZkmxJrTOWDsM1Y5V   (ejemplo)
```

*(NOTA: No se muestra la contraseña real porque no se generó dentro del entorno actual)*

## e) Explicación técnica
- `.bashrc` solo se ejecuta cuando se inicia un **shell interactivo**.
- Al ejecutar un comando directamente con SSH, no se abre un shell → por lo tanto `.bashrc` nunca corre y no puede cerrar la sesión.
- Esto permite leer el archivo protegido sin problemas.

## f) Dificultades encontradas
- Detectar que `.bashrc` estaba manipulando la sesión.  
- Saber cómo saltarse la ejecución del shell usando un comando remoto.

## g) Contraseña obtenida
La contraseña del siguiente nivel se obtuvo con:
```
cat readme
```

## h) Aprendizajes
- Diferencia entre shell interactivo y comandos remotos por SSH.  
- Cómo evitar la ejecución de `.bashrc` malicioso.  
- Importancia del orden de ejecución de scripts en un login shell.  
