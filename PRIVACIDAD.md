# The Wheel Journal: política de privacidad

Última actualización: 17 de noviembre de 2026

The Wheel Journal (en adelante, "la app") es una bitácora para la estrategia de opciones *The Wheel* que funciona en tu equipo. Esta política explica qué datos maneja y adónde van.

## Resumen

- **La app no recopila datos personales.** No tiene cuentas, ni servidor, ni analítica, ni publicidad.
- **Tus operaciones y notas se guardan solo en tu equipo.**
- **Única conexión a internet, opcional:** si conectas tu propia cuenta de Alpaca, la app le pide precios de tus tickers, de tus opciones abiertas y de tres ETF (SPY, QQQ y DIA). Sin tu cuenta, la app no se conecta a internet.

## Datos que guardas en la app

Las operaciones, los montos, las notas, el ánimo, las etiquetas, las cuentas y el capital que registras se guardan en un archivo de base de datos en tu equipo. La app no los envía a ningún lado. Solo salen de tu equipo si tú exportas un archivo (CSV o copia de respaldo) y lo compartes.

## Conexión a internet: precios de mercado

Los precios son opcionales. Para verlos, conectas en Ajustes → Precios de mercado tu propia cuenta de **Alpaca** (`data.alpaca.markets`), con las claves de API que generas en su panel. Se recomienda una cuenta paper, que no usa dinero real. Con la cuenta conectada, la app pide los precios de los tickers con un ciclo abierto al abrirse, cada 10 minutos y cada minuto mientras está abierta la pantalla Posiciones; los dividendos y el historial de SPY, QQQ y DIA, como mucho una vez al día.

- **Qué se envía:** los **símbolos** consultados (por ejemplo, `KO` o el de un contrato de opción) y tus claves de Alpaca, que identifican tu cuenta ante Alpaca. Nunca montos, cantidades, operaciones, notas ni otros datos tuyos.
- **Dónde quedan tus claves:** solo en tu equipo, en el Administrador de credenciales de Windows. No pasan por ningún servidor nuestro, no van en las copias de respaldo ni en el CSV, y la app solo las usa para leer datos de mercado, nunca para operar.
- **Qué recibe Alpaca:** como en cualquier conexión a internet, la dirección IP de tu conexión, tu cuenta (por las claves) y los símbolos consultados. Lo que Alpaca hace con esa información se rige por su propia política de privacidad. The Wheel Journal no está afiliada a Alpaca.
- **Cómo apagarlo:** en Ajustes → Precios de mercado → Desconectar. Las claves se borran de tu equipo y la app deja de conectarse a internet.

## Lo que la app no hace

- No usa cookies, identificadores de publicidad ni herramientas de analítica.
- No envía informes de errores ni de uso.
- No comparte ni vende datos a terceros.

## Borrar tus datos

Tus datos están en tu equipo y los controlas tú:
- **Versión de la Microsoft Store:** al desinstalarla, Windows borra sus datos. Si quieres conservarlos, exporta un CSV o guarda una copia antes.
- **Versiones hasta la 0.4.0 instaladas desde GitHub:** los datos quedan en `%APPDATA%\app.thewheeljournal` y puedes borrar esa carpeta.

## Menores de edad

La app no está dirigida a menores de 13 años y no recopila datos de nadie.

## Cambios

Si esta política cambia, se publicará aquí con una nueva fecha.

## Contacto

Para preguntas sobre privacidad, escribe a [habibjassir en GitHub](https://github.com/habibjassir).
