# Proyecto `login_app` (Fork: Login CRM) — Segunda práctica

Este repositorio contiene la versión modificada del proyecto `login_app` usada como segunda práctica de login (nombre final del repo: FlutterAppLoginCRM).
Se reutilizó la base original y se aplicaron cambios visuales y de configuración para generar una app independiente en tu dispositivo.

## 🎯 Qué cambié en esta práctica

- Actualicé el icono de la app y la imagen de splash (`assets/images/app_icon_512.png`).
- Regeneré los launcher icons y el splash con `flutter_launcher_icons` y `flutter_native_splash`.
- Cambié temporalmente el `applicationId` en `android/app/build.gradle.kts` a `com.example.login_app_clone` para poder instalar esta versión como una app separada en tu teléfono sin sobrescribir la original.
- Ajustes de tema y pequeñas correcciones visuales en la pantalla de login.

Si quieres revertir el `applicationId` para actualizar la app original en lugar de instalar una copia paralela, ver "Revertir applicationId" más abajo.

## 🎯 Características implementadas

### Base
- ✅ Arquitectura limpia con separación de capas
- ✅ Estados sellados (LoginInitial, LoginLoading, LoginSuccess, LoginFailure)
- ✅ Validación robusta de formularios (RegExp para email)
- ✅ Tema centralizado con soporte claro/oscuro
- ✅ Componentes reutilizables

### ✅ Desafío 1: Validación Avanzada y Autofocus
- RegExp completo: `r'^[a-zA-Z0-9_%+-]+@[a-zA-Z0-9-]+\.[a-zA-Z]{2,}$'`
- FocusNode para navegación automática entre campos
- TextInputAction.next/done
- Función `_submitForm()` separada y reutilizable

### ✅ Desafío 2: Gestión Avanzada del Flujo con Cubit
- Estados sellados (abstract LoginState)
- Validación de credenciales: `test@example.com` / `SecretPass`
- AlertDialog para errores
- SnackBar verde para éxitos
- Limpieza automática del formulario
- Estado isRememberMeChecked preservado

### ✅ Desafío 3: Feedback Visual Dinámico
- BlocBuilder solo en botón (eficiencia)
- BlocListener separado para diálogos/SnackBar
- CircularProgressIndicator con color del tema
- Botón inteligente (deshabilita durante carga)

### ✅ Desafío 4: Componentización y Theming
- CustomFormField en `lib/src/core/presentation/widgets/core_widgets.dart`
- Tema centralizado en `lib/src/core/presentation/app_theme.dart`
- Logo responsive (40% ancho pantalla, límites 100-200px)
- Theme.of(context) idiomático (no constantes estáticas)

## 📁 Estructura del Proyecto

```
lib/
├── main.dart                          # Usa AppTheme centralizado
└── src/
    ├── core/
    │   └── presentation/
    │       ├── app_theme.dart         # Temas claro/oscuro
    │       └── widgets/
    │           └── core_widgets.dart  # CustomFormField
    └── features/
        └── auth/
            ├── application/
            │   ├── login_state.dart   # Estados sellados
            │   └── login_cubit.dart   # Lógica de negocio
            └── presentation/
                └── screens/
                    └── login_screen.dart  # UI
```

## 🚀 Ejecutar la App

### 1. Añadir logo (opcional)
```powershell
.\copy_logo_to_assets.ps1 -SourcePath 'C:\ruta\a\tu\imagen.png'
```

### 2. Ejecutar
```powershell
flutter pub get
flutter run -d 6TNZYXFI6LV4LBT8
```
### 2. Regenerar splash y launcher icons (obligatorio si cambias imágenes)
Ejecuta desde la raíz del proyecto:
```powershell
Set-Location 'C:\Users\cesar\Desktop\LoginCRM\login_app'
flutter pub get
dart run flutter_native_splash:create
flutter pub run flutter_launcher_icons:main
flutter clean
flutter run
```

Esto actualizará el splash y los iconos en Android y lanzará la app en el dispositivo conectado.

## 🧪 Probar Funcionalidad

**Credenciales válidas:**
- Email: `test@example.com`
- Password: `SecretPass`

**Flujo:**
1. Email → presiona "siguiente" → foco cambia a password ✓
2. Password → presiona "listo" en teclado → envía formulario ✓
3. Botón muestra spinner 2s ✓
4. **Éxito**: SnackBar verde + formulario limpio ✓
5. **Error**: AlertDialog rojo ✓

## 💡 Principios Aplicados

- Arquitectura Limpia
- DRY (Don't Repeat Yourself)
- Responsabilidad Única
- Componentización
- Theming Idiomático
- Responsive Design
- Estado Eficiente

## 🛠️ Tecnologías

- Flutter SDK >=2.18.0 <3.0.0
- flutter_bloc ^8.1.1
- Material Design 3

## 📦 Subir este proyecto a un repo nuevo (ejemplo)
Si quieres subir este fork a un repo nuevo en GitHub (ej: `FlutterAppLoginCRM`), usa los comandos:
```powershell
Set-Location 'C:\Users\cesar\Desktop\LoginCRM\login_app'
git add .
git commit -m "Practica: segundo login — actualizar icono, splash y applicationId para copia"
git remote add crm https://github.com/CesarLey/FlutterAppLoginCRM.git
git push -u crm main
```

Si tu rama principal se llama `master` cambia `main` por `master`.

## 🔁 Revertir applicationId (opcional)
Si prefieres que esta versión actualice la app original en tu móvil en lugar de instalar una copia separada, edita `android/app/build.gradle.kts` y cambia:
```kotlin
applicationId = "com.example.login_app_clone"
```
por
```kotlin
applicationId = "com.example.login_app"
```
Luego vuelve a compilar y reinstalar.

---
Si quieres, puedo crear el commit y ejecutar el push por ti (necesito la URL del repo y permiso). Si prefieres hacerlo tú, copia y pega los comandos anteriores en PowerShell.
