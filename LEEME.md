# Outher Heaven (Android e iOS)

La app muestra https://outherheaven.lovable.app, así que los cambios que hagas en Lovable aparecen solos.

## Preparar (necesitas Node 20 o superior)
    npm install

## Android (necesitas Android Studio)
    npx cap add android
    npx capacitor-assets generate --android
    npx cap open android
En Android Studio: Build > Build APK(s).

Sin instalar Android Studio: sube esta carpeta (incluida .github) a un repositorio de GitHub,
abre la pestaña Actions y descarga "outher-heaven-apk" cuando termine.

## iOS (necesitas un Mac con Xcode y CocoaPods)
    npx cap add ios
    npx capacitor-assets generate --ios
    npx cap open ios
En Xcode elige tu equipo en "Signing & Capabilities" y pulsa Run.

## Publicar en las tiendas
- Google Play: cuenta de desarrollador (pago único) y un AAB firmado.
- App Store: cuenta de Apple Developer (pago anual). Apple suele rechazar apps que solo muestran una web.
