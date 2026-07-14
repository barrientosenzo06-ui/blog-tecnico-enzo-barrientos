# Mi desafío técnico: Optimizar una web que cargaba muy lento

## 1. Contexto
Para la materia de Desarrollo Web tenía que entregar un sitio con galería de fotos. Lo hice con HTML y CSS.

## 2. Problema
Cuando subí 15 imágenes, la web tardaba más de 15 segundos en cargar. En celular directamente no abría. Pensé que había roto el código.

## 3. Acciones
Lo primero fue revisar el código pero estaba bien. Luego noté que cada imagen pesaba 4MB. 
Solución: Usé una herramienta para comprimirlas a 200KB y cambié el formato a .webp. 
También agregué "loading=lazy" para que carguen solo al scrollear.
Post-mortem: El error fue no pensar en el peso de los archivos desde el inicio.

## 4. Aprendizajes
Aprendí que el peso de las imágenes afecta muchísimo el rendimiento. Ahora siempre optimizo antes de subir. También aprendí a usar las herramientas de desarrollador del navegador para medir velocidad.

## 5. Reflexión sobre Feedback
Le mostré la web a mi hermana y me dijo que en su celu viejo seguía lenta. Gracias a eso implementé el lazy loading y mejoró un montón.

*Enlace a este commit*: 
https://github.com/barrientosenzo06-ui/blog-tecnico-enzo-barrientos/commit/9a9829731a2684a15f87e3de919ccd8a581648a32
