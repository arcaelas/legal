---
title: Política de Privacidad — La Arepera
---

[← Arcaelas Legal](../../)

# Política de Privacidad — La Arepera

Vigente desde el 9 de diciembre de 2026.

> **TL;DR:** La Arepera es un juego móvil (gratuito en Android y de pago único de $0.99 USD en iOS) con compras integradas opcionales de paquetes de diamantes y videos publicitarios con recompensa opcionales servidos por Google AdMob en Android y iOS. Usamos Firebase (Analytics, Crashlytics y Remote Config) para estabilidad, diagnóstico de fallos y configuración dinámica de recompensas. Si decides iniciar sesión en Google Play Juegos o Apple Game Center / iCloud, tu progreso, logros y puntajes se sincronizan en esos servicios; también puedes jugar sin iniciar sesión usando solo el almacenamiento local de tu dispositivo.

## Quiénes somos

La Arepera (paquete `com.arcaelas.arepera`) es un juego móvil (gratuito en Android y de pago de $0.99 USD en iOS) publicado exclusivamente por **Arcaelas Insiders, LLC** (Florida, Estados Unidos). Esta política describe cómo se recopilan, usan y protegen los datos cuando juegas en Android o iOS.

## Qué datos recopilamos y qué servicios usamos

Arcaelas Insiders, LLC no opera servidores propios de cuentas de usuario ni solicita registro propio. Para el funcionamiento del juego, la entrega de compras, los anuncios opcionales, la analítica y el guardado en la nube, utilizamos los siguientes servicios de terceros:

### 1. Compras integradas (Google Play Billing y Apple StoreKit)

El juego ofrece paquetes consumibles opcionales de diamantes (`diamonds_50` de 50 diamantes, `diamonds_100` de 100 diamantes y `diamonds_300` de 300 diamantes).

- Todas las compras de bienes digitales se procesan exclusivamente a través de **Google Play Billing** en Android y **Apple StoreKit** en iOS. No se utiliza Apple Pay ni Google Pay de forma directa para bienes digitales.
- Arcaelas Insiders, LLC nunca recibe ni almacena datos de tarjetas bancarias ni información financiera de pago.
- El juego guarda localmente en tu dispositivo los tokens de compra necesarios únicamente para garantizar la entrega idempotente de los diamantes adquiridos (por ejemplo, para completar una entrega pendiente y evitar acreditaciones duplicadas).

### 2. Anuncios con recompensa (Google AdMob, Google UMP y Apple ATT)

Tanto en Android como en iOS, el juego ofrece videos publicitarios con recompensa opcionales e iniciados únicamente por el usuario (por ejemplo, al tocar la opción correspondiente para obtener diamantes). Nunca se muestran anuncios intersticiales ni forzados sin tu solicitud.

- Los anuncios son servidos por **Google AdMob**. Para mostrarlos, limitar su frecuencia, medir su rendimiento y prevenir el fraude, Google puede recopilar y tratar el identificador de publicidad del dispositivo, la dirección IP (de la cual se deriva una ubicación aproximada), datos del dispositivo y de la aplicación (modelo, sistema operativo, idioma, diagnósticos) e interacciones con los anuncios.
- Donde la ley lo exige, el juego solicita tu consentimiento previo mediante el formulario **Google UMP (User Messaging Platform)** antes de cargar anuncios.
- En iOS, antes de solicitar anuncios personalizados, el juego muestra el aviso de autorización **Apple App Tracking Transparency (ATT)**. Puedes rechazar el seguimiento en ATT y seguir jugando normalmente; en ese caso, o si limitas el seguimiento desde los ajustes del sistema, solo se mostrarán anuncios no personalizados (si hubiera disponibilidad) o podrás seguir jugando sin ver anuncios personalizados.
- Puedes restablecer o limitar el identificador de publicidad en cualquier momento desde los ajustes de tu dispositivo (en Android: Ajustes → Google → Anuncios; en iOS: Ajustes → Privacidad y seguridad → Rastreo).
- El tratamiento de Google se rige por la [Política de Privacidad de Google](https://policies.google.com/privacy?hl=es) y [Cómo usa Google la información de las apps que usan sus servicios](https://policies.google.com/technologies/partner-sites?hl=es).

### 3. Analítica, diagnóstico y configuración remota (Firebase)

Utilizamos servicios de **Firebase** (Google LLC) para mantener y mejorar la estabilidad del juego:

- **Firebase Analytics:** registra eventos agregados de uso y jugabilidad para comprender el rendimiento general de la aplicación.
- **Firebase Crashlytics:** recopila informes técnicos de errores y cierres inesperados (trazas de pila, modelo de dispositivo, versión del sistema operativo y estado de la app en el momento del fallo) para diagnosticar y corregir problemas.
- **Firebase Remote Config:** descarga parámetros de configuración remota, como límites dinámicos de recompensas, sin recopilar datos personales identificables.

### 4. Guardado en la nube y servicios de juego (Google Play Juegos y Apple Game Center / iCloud)

El inicio de sesión es completamente opcional. Si decides iniciar sesión:

- **Android:** **Google Play Games Services** sincroniza tu progreso en la nube, logros y tablas de clasificación.
- **iOS:** **Apple Game Center** sincroniza tus logros y tablas de clasificación, y **iCloud Saved Games** sincroniza tu progreso en la nube.

Esos servicios reciben tu identificador de jugador, nombre público de jugador, progreso, logros y puntajes bajo la [Política de Privacidad de Google](https://policies.google.com/privacy?hl=es) y la [Política de Privacidad de Apple](https://www.apple.com/legal/privacy/es/). Si prefieres no iniciar sesión, el juego funciona en modo local sin conexión guardando tu progreso únicamente en el almacenamiento local del dispositivo (`Preferences`).

## Datos almacenados localmente en tu dispositivo

El juego guarda en el almacenamiento local de la aplicación (`Preferences`):

- Tu progreso de partida: dinero, nivel, construcciones de cada local, mejoras, empleados contratados y sus niveles.
- Tus ajustes de sonido, música y vibración.
- Tokens locales de compras integradas para entrega idempotente.
- Logros y puntajes pendientes de sincronizar cuando juegas sin conexión.

## Permisos del sistema

- **Internet y estado de la red:** para compras integradas, anuncios opcionales, analítica/diagnóstico con Firebase y sincronización opcional en la nube.
- **Identificador de publicidad / Rastreo (ATT en iOS):** únicamente para anuncios con recompensa opcionales de Google AdMob, sujeto a tu consentimiento mediante Google UMP y/o Apple ATT.
- **Vibración:** para retroalimentación háptica durante el juego.

El juego no accede a contactos, fotos, cámara, micrófono ni ubicación precisa.

## Compartición con terceros

Arcaelas Insiders, LLC no vende datos personales. Los datos técnicos o de juego mencionados se comparten únicamente con los proveedores necesarios para operar dichas funciones: Google LLC (Google Play Billing, Google Play Games Services, Google AdMob / UMP y Firebase) y Apple Inc. (Apple StoreKit, Game Center e iCloud).

## Retención y eliminación de datos

Tu progreso local permanece en tu dispositivo mientras la app esté instalada. Puedes eliminar tanto los datos locales como los datos sincronizados en Google Play Juegos o Apple Game Center / iCloud siguiendo las instrucciones detalladas en la [página de eliminación de datos](../deletion/).

## Menores de edad

El juego es apto para todo público, pero no está dirigido a menores de 13 años. Arcaelas Insiders, LLC no recopila deliberadamente datos personales de menores de edad.

## Cambios a esta política

Si actualizamos esta política, publicaremos la nueva versión en esta misma dirección y actualizaremos la fecha de vigencia.

## Términos

El uso del juego también se rige por los [Términos y Condiciones](../terms/).

## Contacto

Para cualquier consulta sobre privacidad: [com.arcaelas.arepera@arcaelas.com](mailto:com.arcaelas.arepera@arcaelas.com).

---

# Privacy Policy — La Arepera

Effective December 9, 2026.

> **TL;DR:** La Arepera is a mobile game (free to download on Android and $0.99 USD on iOS) with optional diamond pack in-app purchases and optional user-initiated rewarded video ads served by Google AdMob on Android and iOS. We use Firebase (Analytics, Crashlytics, and Remote Config) for stability, crash diagnostics, and dynamic reward limits. If you choose to sign in to Google Play Games Services or Apple Game Center / iCloud, your progress, achievements, and scores sync with those services; you can also play without signing in using local-only storage on your device.

## Who we are

La Arepera (package `com.arcaelas.arepera`) is a mobile game (free on Android and $0.99 USD on iOS) published exclusively by **Arcaelas Insiders, LLC** (Florida, United States). This policy explains how data is collected, used, and protected when you play on Android or iOS.

## What data we collect and services we use

Arcaelas Insiders, LLC does not operate proprietary user-account servers and does not require you to register a proprietary account. To run the game, deliver purchases, serve optional ads, collect diagnostics, and support cloud saves, we use the following third-party services:

### 1. In-app purchases (Google Play Billing and Apple StoreKit)

The game offers optional consumable diamond packs (`diamonds_50` for 50 diamonds, `diamonds_100` for 100 diamonds, and `diamonds_300` for 300 diamonds).

- All digital goods purchases are processed exclusively through **Google Play Billing** on Android and **Apple StoreKit** on iOS. Apple Pay and Google Pay are not used directly for digital goods.
- Arcaelas Insiders, LLC never receives or stores payment card details or financial payment credentials.
- The game stores local purchase tokens on your device solely for idempotent delivery of purchased diamonds (to complete pending deliveries and prevent duplicate grants).

### 2. Rewarded video ads (Google AdMob, Google UMP, and Apple ATT)

On both Android and iOS, the game offers optional, user-initiated rewarded video ads (shown only when you choose to watch an ad in exchange for in-game diamonds). No forced or unprompted interstitial ads are displayed.

- Ads are served by **Google AdMob**. To serve ads, cap frequency, measure performance, and prevent fraud, Google may collect and process your device advertising identifier, IP address (used to infer approximate location), device and app metadata (model, operating system, language, diagnostics), and ad interactions.
- Where legally required, the game requests your consent through **Google UMP (User Messaging Platform)** before requesting ads.
- On iOS, before requesting personalized ads, the game presents the **Apple App Tracking Transparency (ATT)** authorization prompt. You may decline ATT tracking and continue playing normally; if you decline or restrict tracking in system settings, only non-personalized ads may be shown when available, or you may play without personalized ads.
- You can reset or limit ad tracking at any time in your device settings (Android: Settings → Google → Ads; iOS: Settings → Privacy & Security → Tracking).
- Google's processing is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).

### 3. Analytics, diagnostics, and remote configuration (Firebase)

We use **Firebase** services (Google LLC) to maintain and improve game stability:

- **Firebase Analytics:** records aggregated usage and gameplay events to understand overall app performance.
- **Firebase Crashlytics:** collects technical crash reports (stack traces, device model, OS version, and app state at the time of a crash) to diagnose and fix errors.
- **Firebase Remote Config:** fetches remote configuration parameters, such as dynamic reward limits, without collecting personally identifiable information.

### 4. Cloud save and game services (Google Play Games Services and Apple Game Center / iCloud)

Signing in is completely optional. If you choose to sign in:

- **Android:** **Google Play Games Services** syncs your cloud save progress, achievements, and leaderboards.
- **iOS:** **Apple Game Center** syncs your achievements and leaderboards, and **iCloud Saved Games** syncs your cloud save progress.

These services receive your player ID, public player name, progress, achievements, and scores under [Google's Privacy Policy](https://policies.google.com/privacy) and [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). If you prefer not to sign in, offline local-only storage (`Preferences`) remains available on your device.

## Data stored locally on your device

The game stores the following in local app storage (`Preferences`):

- Your game progress: cash, level, shop buildings, upgrades, hired employees, and their levels.
- Your sound, music, and vibration settings.
- Local purchase tokens for idempotent delivery.
- Pending achievements and scores while playing offline.

## System permissions

- **Internet and network state:** used for in-app purchases, optional rewarded ads, Firebase analytics/diagnostics, and optional cloud sync.
- **Advertising ID / Tracking (ATT on iOS):** used solely for optional Google AdMob rewarded ads, subject to your consent via Google UMP and/or Apple ATT.
- **Vibration:** used for haptic feedback during gameplay.

The game does not access your contacts, photos, camera, microphone, or precise location.

## Third-party sharing

Arcaelas Insiders, LLC does not sell personal data. Technical and gameplay data described above is shared only with the providers required to operate those features: Google LLC (Google Play Billing, Google Play Games Services, Google AdMob / UMP, and Firebase) and Apple Inc. (Apple StoreKit, Game Center, and iCloud).

## Data retention and deletion

Your local progress remains on your device while the app is installed. You can delete both local storage and data synced to Google Play Games Services or Apple Game Center / iCloud by following the step-by-step instructions on our [data deletion page](../deletion/).

## Children's privacy

The game is suitable for general audiences, but is not directed to children under 13. Arcaelas Insiders, LLC does not knowingly collect personal data from children.

## Changes to this policy

If we update this policy, we will publish the new version at this URL and update the effective date.

## Terms

Use of the game is also governed by the [Terms and Conditions](../terms/).

## Contact

For any privacy inquiries: [com.arcaelas.arepera@arcaelas.com](mailto:com.arcaelas.arepera@arcaelas.com).

© 2026 Arcaelas Insiders, LLC
