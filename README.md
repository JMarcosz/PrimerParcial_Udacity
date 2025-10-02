# Primer Parcial - Udacity (Android Studio)

Este repositorio contiene múltiples proyectos Android, organizados en carpetas independientes.  
Cada carpeta debe abrirse y ejecutarse como un proyecto separado en Android Studio.

---

## Estructura del repositorio
- `/ProyectoA` → Proyecto Android independiente  
- `/ProyectoB` → Proyecto Android independiente  
- `/ProyectoC` → Proyecto Android independiente  

*(Los nombres son de ejemplo, ajusta según tu estructura real)*

---

## Requisitos
- Android Studio (versión actual recomendada)  
- Gradle: Los proyectos están configurados para usar distintas versiones de Gradle según el caso:
  - Algunas carpetas requieren Gradle 7.x con JVM 13
  - Otras están configuradas para Gradle 8.x con JVM 17
  - Algunas usan la versión más reciente, Gradle 9.x con JVM 21

Importante: Al abrir cada carpeta, asegúrate de que Android Studio detecte la versión de Gradle y JDK adecuada.  
Puedes configurarlo en:  
`File → Project Structure → Gradle Settings`  

---

## Cómo correr cada proyecto
1. Abre Android Studio.  
2. Selecciona **File → Open...** y elige la carpeta del proyecto que quieras probar.  
3. Android Studio descargará las dependencias y sincronizará Gradle automáticamente.  
4. Verifica la configuración de Gradle JDK según la versión indicada en cada carpeta:  
   - 13, 17 o 21.  
5. Corre el proyecto en un emulador o dispositivo físico.

---

## Notas adicionales
- Cada proyecto es independiente, no comparten `build.gradle`.  
- Si tienes problemas con compatibilidad de versiones:
  - Ajusta el `gradle-wrapper.properties` de cada proyecto.  
  - Revisa las secciones `compileOptions` y `kotlinOptions` en `build.gradle`.  
- Usa el JDK embebido de Android Studio solo si coincide con la versión requerida por el proyecto.

---

Autor: **Jean Marco Marte Rivera**  
Matrícula: **2025-0014**
