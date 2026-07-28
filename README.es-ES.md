<div align="center">
  <p>
 <a href="https://discord.com/api/oauth2/authorize?client_id=692060368780001300&permissions=138042273056&scope=bot%20applications.commands"><img  src="https://cdn.discordapp.com/icons/694418750807736330/d6cce554798fdcd441d6b3e487ba116e.webp?size=4096" width="300" alt="Quran" /></a>
  </p>
  </div>

  <p align="center">
  <a href="https://discord.com/api/oauth2/authorize?client_id=692060368780001300&permissions=138042273056&scope=bot%20applications.commands"><img src="https://img.shields.io/static/v1?label=Invite%20Me&message=Add Bot&plastic&color=5865F2&logo=discord&style=for-the-badge"></a>
   <a href="https://discord.gg/3rZjSyS"><img src="https://img.shields.io/discord/694418750807736330?https://img.shields.io/static/v1?text=f&style=for-the-badge&logo=discord&logoColor=fff" alt="Discord server" /></a>
    <a href="LICENSE">
        <img src="https://img.shields.io/github/license/4i8/quranbot?label=License&style=for-the-badge">
    </a>
    <a href="https://github.com/4i8/quranbot/stargazers">
        <img src="https://img.shields.io/github/stars/4i8/quranbot?label=Stars&style=for-the-badge">
    </a>
    <a href="https://github.com/4i8/quranbot/releases/latest">
        <img src="https://img.shields.io/github/v/release/4i8/quranbot?label=Latest%20Version&style=for-the-badge">
    </a>
    <a href="https://github.com/4i8/quranbot/commit/master">
        <img src="https://img.shields.io/github/last-commit/4i8/quranbot?label=Last%20Update&style=for-the-badge">
    </a>
    <img src="https://img.shields.io/github/languages/code-size/4i8/quranbot?label=Size&style=for-the-badge">
    <a href="https://github.com/4i8/quranbot/issues">
        <img src="https://img.shields.io/github/issues/4i8/quranbot?label=Issues&style=for-the-badge">
    </a>
</p>

[ Ir a la Versión Árabe || الذهاب لنسخة العربية](README.ar.md)

## Consideraciones

-   La comunidad puede **contribuir** realizando mejoras y añadiendo nuevas funciones.
-   **El proyecto no tiene fines de lucro** ⚠
    -   Nunca está permitido vender este bot y será procesado legalmente.

## Instalación

1. Clonar QuranBot con `git clone`
    ```bash
    	git clone https://github.com/4i8/quranbot.git
    	cd quranbot
    ```
2. Instalar Paquetes
    ```bash
    	npm install
    ```

#### **Renombrar `src/config.example.json` a `src/config.json`**

3. Añadir tus Tokens a `src/config.json`
    ```json
    {
    	"BOT_TOKEN": "<REQUIRD>",
    	"TEST_BOT_TOKEN": "<REQUIRD>",
    	"Mongo_DB": "<REQUIRD>"
    }
    ```

## Ejecutar Localmente

```bash
	npm run start
```

## Lista de Comandos

| Comando     | Descripción                                                          | Uso \| Ejemplos                                    | Adicional                                                                                                                                                   |
| ----------- | -------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| /play       | Reproduce el Corán en un canal de voz con más de 130 Recitadores     | /play "Ahmad Al-Hawashi" Al-Baqara                   | Soporta la función de búsqueda para escribir el nombre de la surah, el recitador, el número de la surah o el número del recitador, y dará opciones |
| /pause      | Pausa la Recitación.                                                | /pause                                               |                                                                                                                                                              |
| /resume     | Reanuda la Recitación.                                               | /resume                                              |                                                                                                                                                              |
| /volume     | Ajusta el volumen con un rango (10-150)                                | /volume 55<br>/volume 88                             |                                                                                                                                                              |
| /nowplaying | Muestra información sobre lo que se está reproduciendo ahora.                       | /nowplaying                                          |                                                                                                                                                              |
| /queue      | Muestra la cola de reproducción                                        | /queue                                               |                                                                                                                                                              |
| /loop       | Alterna el modo de bucle (On/Off)                                      | /loop                                                |                                                                                                                                                              |
| /seek       | Salta a un tiempo específico en la pista actual.                             | /seek 2:30:10                                        |                                                                                                                                                              |
| /skip       | Salta al siguiente elemento en la cola                                   | /skip                                                |                                                                                                                                                              |
| /stop       | Limpia la cola y detiene la Recitación.                            | /stop                                                |                                                                                                                                                              |
| /qasas      | Reproduce las historias de los profetas.                                   | /qasas ما قبل خلق آدم عليه السلام                    | Voces de Nabil Al-Awadi y Tariq Al-Suwaidan en alta calidad                                                                                            |
| /quran      | Muestra y navega por las páginas del Santo Corán.                      | /quran <surah\|page>                                 |                                                                                                                                                              |
| /azkar      | Ajusta la configuración del sistema de Azkar.                                    | /azkar <text-channnel> <periodic-time> <embed-color> | Sistema Azkar: envía Azkar en el canal de texto periódicamente.                                                                                                     |
| /khutma     | Ajusta la configuración del sistema de Khutma.                                   | /khutma <text-channel> <periodic-time> <embed-color> |                                                                                                                                                              |
| /language   | Cambia el idioma del bot.                                      | /language <العربية\|English\|French>                 |                                                                                                                                                              |
| /prayer     | Ajusta la configuración del Recordatorio de Oración.                          | /prayer <text-channel> <country> <mention>           |                                                                                                                                                              |
| /reset      | Restablece el chat (canal de texto) de los sistemas Azkar, Khutma y Oración.   | /reset                                               |                      
| /recovery      | Activa el sistema de recuperación en caso de que el bot se reinicie   | /recovery                                               |                                                                                                                                           |

## Desarrolladores

-   [@Arth(4i8)](https://github.com/4i8)
-   [@albatranomar](https://github.com/albatranomar)

## Licencia

[Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0)

## Contribuciones

¡Las contribuciones siempre son bienvenidas!<br>
Consulta `contributing.md` para saber cómo empezar.<br>
Por favor, cumple con el [`código de conducta`](https://github.com/4i8/QuranBot/blob/master/CODE_OF_CONDUCT.md) de este proyecto.
