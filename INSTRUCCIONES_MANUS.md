# 🤖 INSTRUCCIONES PARA MANUS AI

## 📦 Archivos a Subir

Tienes una carpeta llamada `vcode-completo/` con esta estructura:

```
vcode-completo/
├── .github/
│   └── workflows/
│       └── release.yml
├── .gitignore
├── compilador/
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── lexer.rs
│       ├── parser.rs
│       ├── ast.rs
│       └── ejecutor.rs
├── ejemplos/
│   ├── hola.vc
│   ├── variables.vc
│   ├── control_flujo.vc
│   ├── funciones.vc
│   └── vr_demo.vc
├── README.md
├── QUICKSTART.md
├── ARCHITECTURE.md
├── CONTRIBUTING.md
├── INSTALL.md
├── LICENSE
└── ... (otros .md)
```

---

## 🎯 TAREA COMPLETA PARA MANUS AI

### FASE 1: Crear el Repositorio

```
1. Ve a: https://github.com/new

2. Repository name: V-Code

3. Description: Lenguaje de programación nativo para VR en español

4. Selecciona: Public

5. NO marques "Add a README file"

6. NO marques "Add .gitignore"

7. Selecciona License: MIT License

8. Click en "Create repository"
```

---

### FASE 2: Subir Todos los Archivos

```
9. En la página del nuevo repositorio, busca el botón "uploading an existing file"
   (O ve directamente a: https://github.com/PaoloGonzalez776/V-Code/upload)

10. Arrastra TODA la carpeta vcode-completo/ al navegador
    IMPORTANTE: Arrastra TODO el contenido de la carpeta, incluyendo:
    - La carpeta .github/ (completa con workflows/)
    - La carpeta compilador/ (completa con src/)
    - La carpeta ejemplos/ (con todos los .vc)
    - Todos los archivos .md
    - El archivo .gitignore
    - El archivo LICENSE

11. Espera a que se carguen TODOS los archivos
    (Puede tardar 1-2 minutos)

12. En "Commit changes":
    Mensaje: "V-Code v0.1.0 - Compilador completo con GitHub Actions"

13. Click en "Commit changes" (botón verde)
```

---

### FASE 3: Verificar que TODO se Subió

```
14. Ve a: https://github.com/PaoloGonzalez776/V-Code

15. Verifica que veas esta estructura:
    - .github/
    - .gitignore
    - compilador/
    - ejemplos/
    - README.md
    - LICENSE
    - ... (otros archivos)

16. MUY IMPORTANTE: Click en la carpeta .github/
    Luego click en workflows/
    Verifica que existe el archivo release.yml
    
    Si NO existe, créalo manualmente:
    - Click "Add file" → "Create new file"
    - Nombre: .github/workflows/release.yml
    - Copia el contenido del archivo release.yml que está en tu carpeta local
    - Commit
```

---

### FASE 4: Crear el Release (Esto Activa la Compilación)

```
17. Ve a: https://github.com/PaoloGonzalez776/V-Code/releases

18. Click en "Create a new release" (botón verde)

19. En "Choose a tag", escribe: v0.1.0

20. Click en "+ Create new tag: v0.1.0 on publish"

21. En "Release title", escribe: V-Code v0.1.0 - Primer Release

22. En "Describe this release", copia y pega:

# 🚀 V-Code v0.1.0

Primer release oficial del lenguaje de programación nativo para VR en español.

⏳ **Los binarios se están compilando automáticamente...**  
Espera 3-4 minutos y aparecerán aquí abajo.

## ✨ Características

- ✅ Sintaxis en español nativa
- ✅ Variables y funciones
- ✅ Control de flujo (si, mientras, para)
- ✅ Preparado para VR
- ✅ Sin dependencias

## 📚 Documentación

Ver README.md para sintaxis completa y ejemplos.

23. Scroll abajo

24. Click en "Publish release" (botón verde)
```

---

### FASE 5: Verificar la Compilación

```
25. Ve a: https://github.com/PaoloGonzalez776/V-Code/actions

26. Deberías ver un workflow llamado "Compilar y Publicar V-Code"
    con un círculo amarillo (⚫️) que significa "Running"

27. Espera 4-5 minutos (la compilación tarda un poco)

28. Refresca la página cada 30 segundos

29. Cuando el círculo se ponga verde (✅), la compilación terminó exitosamente

30. Si el círculo se pone rojo (❌), la compilación falló:
    - Click en el workflow
    - Click en cualquier job que falló
    - Toma screenshot del error
    - Reporta el error
```

---

### FASE 6: Verificar los Binarios

```
31. Ve a: https://github.com/PaoloGonzalez776/V-Code/releases/tag/v0.1.0

32. Refresca la página (F5)

33. Deberías ver 5 archivos:
    ✅ Source code (zip)
    ✅ Source code (tar.gz)
    ✅ v-code-0.1.0-linux-x64.tar.gz      ← BINARIO LINUX
    ✅ v-code-0.1.0-windows-x64.zip       ← BINARIO WINDOWS
    ✅ v-code-0.1.0-macos-arm64.tar.gz    ← BINARIO MACOS

34. Toma screenshot de la página del release

35. ¡LISTO! V-Code está publicado con binarios funcionales
```

---

## 🆘 Si Algo Sale Mal

### Error: ".github/workflows/release.yml no se subió"

```
Solución:
1. Ve a https://github.com/PaoloGonzalez776/V-Code
2. Click en "Add file" → "Create new file"
3. En el nombre escribe: .github/workflows/release.yml
4. Copia el contenido del archivo release.yml de tu carpeta local
5. Commit
6. Vuelve a FASE 4 (crear el release)
```

### Error: "La compilación falló"

```
Solución:
1. Click en el workflow fallido en Actions
2. Lee el error
3. Busca líneas que digan "error:" o "failed"
4. Toma screenshot
5. Reporta el error con el screenshot
```

### Error: "No aparecen los binarios después de 5 minutos"

```
Solución:
1. Ve a Actions
2. Verifica que el workflow haya terminado (círculo verde ✅)
3. Si terminó pero no hay binarios, el workflow tiene un error en la parte de release
4. Toma screenshot de los logs del workflow
5. Reporta el error
```

---

## ✅ Resultado Final Esperado

Cuando todo funcione correctamente:

1. ✅ Repositorio creado: https://github.com/PaoloGonzalez776/V-Code
2. ✅ Todos los archivos subidos (incluido .github/)
3. ✅ Release v0.1.0 creado
4. ✅ GitHub Actions ejecutó exitosamente
5. ✅ 3 binarios disponibles para descargar

**Cualquier programador puede ahora:**

```bash
# Descargar el binario para su sistema
wget https://github.com/PaoloGonzalez776/V-Code/releases/download/v0.1.0/v-code-0.1.0-linux-x64.tar.gz

# Extraer
tar -xzf v-code-0.1.0-linux-x64.tar.gz
cd v-code-0.1.0

# Usar (SIN instalar Rust)
./vcode ejemplos/hola.vc
```

---

## 📋 Checklist Final

- [ ] Repositorio V-Code creado
- [ ] Carpeta .github/workflows/ existe
- [ ] Archivo release.yml existe
- [ ] Carpeta compilador/ con todo el código
- [ ] Carpeta ejemplos/ con archivos .vc
- [ ] README.md y LICENSE presentes
- [ ] Release v0.1.0 creado
- [ ] GitHub Actions ejecutó (círculo verde)
- [ ] 5 archivos en el release (2 source + 3 binarios)

---

**Tiempo estimado total: 10-15 minutos (incluyendo espera de compilación)**
