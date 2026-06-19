# Punto Útil — Sistema de inventario

Esta carpeta contiene el código completo de tu app, lista para publicarse como un sitio
web propio (con su URL fija), sin depender de Claude. Tus datos van a guardarse en el
almacenamiento del navegador del dispositivo donde la uses.

## Cómo publicarla gratis en Vercel (sin saber programar)

### Paso 1: Crear una cuenta en Vercel
1. Andá a https://vercel.com
2. Tocá "Sign Up" y elegí "Continue with GitHub" (te va a pedir crear también una
   cuenta de GitHub si no tenés — es gratis, solo necesitás un email).

### Paso 2: Subir el código a GitHub
1. Andá a https://github.com/new
2. Ponele un nombre al repositorio, por ejemplo `punto-util`.
3. Dejalo en "Public" o "Private" (cualquiera funciona) y tocá "Create repository".
4. En la página que aparece, buscá la opción **"uploading an existing file"** (subir
   un archivo existente) y arrastrá ahí TODOS los archivos y carpetas de esta carpeta
   (`punto-util-web`), manteniendo la estructura de carpetas tal cual está.
5. Tocá "Commit changes" abajo de todo para guardar la subida.

### Paso 3: Conectar Vercel con tu repositorio
1. Volvé a https://vercel.com y tocá "Add New..." → "Project".
2. Vas a ver tu repositorio `punto-util` en la lista — tocá "Import".
3. Vercel detecta automáticamente que es un proyecto Vite. No hace falta tocar
   ninguna configuración. Tocá "Deploy".
4. Esperá un minuto. Cuando termine, te va a dar una URL como
   `https://punto-util-tuusuario.vercel.app` — esa es tu app, ya online.

### Paso 4: Usarla como una app en tu celular
1. Abrí esa URL en Chrome desde tu celular.
2. Tocá los tres puntos (⋮) arriba a la derecha de Chrome.
3. Elegí "Agregar a pantalla de inicio" (o "Instalar app", según tu versión de Chrome).
4. Listo — te va a quedar un ícono en tu celular que abre la app a pantalla completa,
   como si fuera una app instalada de verdad.

## Importante sobre tus datos

- Los datos se guardan en el navegador del dispositivo donde la uses (localStorage).
  Eso significa que si la abrís desde el celular, los datos quedan en el celular; si
  la abrís desde la computadora, quedan ahí. No se comparten automáticamente entre
  dispositivos.
- Usá la función de "Respaldo completo" (en la pestaña Contabilidad) seguido, así
  siempre tenés una copia de tus datos a mano por si cambiás de dispositivo o
  necesitás restaurar algo.
- Si en el futuro querés que los datos se sincronicen automáticamente entre varios
  dispositivos (por ejemplo, tu celular y el de un empleado), eso ya requiere un paso
  más: una base de datos real en la nube. Es algo que se puede armar más adelante si
  hace falta.

## Si en el futuro querés seguir mejorando la app

Pegale este mismo código a Claude y pedile los cambios que necesites — funciona
exactamente igual que cuando lo hacíamos como artifact, solo que ahora vive en tu
propio sitio en vez de dentro de Claude.
