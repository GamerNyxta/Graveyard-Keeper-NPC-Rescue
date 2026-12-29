# Graveyard Keeper • Rescate de PNJ

[English instructions](#english) · Español / English · Herramienta experimental de la comunidad

Recupera posiciones de PNJ, zombis trabajadores y la caja de servicios reales cuando las dos coordenadas guardadas de X e Y están en (0, 0). La herramienta funciona en el navegador sin instalar programas ni enviar la partida a un servidor. No está afiliada a los desarrolladores del juego.

## Uso

1. Cierra el juego. Copia la carpeta completa fuera del directorio de guardado. En Windows, prueba con `%USERPROFILE%\AppData\LocalLow\Lazy Bear Games\Graveyard Keeper`.
2. Descarga `index.html` y ábrelo con un navegador de escritorio, o utiliza el siguiente link https://gamernyxta.github.io/Graveyard-Keeper-NPC-Rescue/. Usa **Español** o **English** para cambiar de idioma sin perder la selección. Si el navegador lo permite, se recuerda el idioma en este dispositivo. Si el navegador muestra un aviso de subida al elegir una carpeta, el HTML procesa los archivos localmente. También puedes seleccionar archivos sueltos.
3. Indica la ranura (1 por defecto) y pulsa **Elegir carpeta**. Para la ranura 1, debe contener directamente `1.dat`. Se revisan sus respaldos numerados en orden, empezando por `1.dat.backup.1`. Otras ranuras y subcarpetas se omiten.
4. Revisa cada sugerencia. Excluye con **Sin cambios** los personajes que funcionan bien. No mezcles partidas distintas. Un mismo nombre e ID no garantiza que dos archivos sean de la misma partida.
5. Pulsa **Descargar copia**. Con el juego cerrado, renombra la descarga al nombre original de la ranura y reemplaza solo el archivo .dat. Conserva .info y los respaldos.
6. Comprueba el resultado antes de guardar. Si hay problemas, cierra el juego y vuelve a poner el original.

## Límites y comprobaciones

- Solo se ofrecen cambios si las dos posiciones están en el origen. El origen puede ser intencional. Las coordenadas de una copia anterior pueden corresponder a otro horario.
- Para cada registro se exige el mismo nombre interno e ID y dos posiciones coherentes en el respaldo. Se descartan el origen y el punto compartido (15070, −6194). La caja real #13873 dispone además de una referencia integrada en (1480, −1416).
- Se vuelven a leer los datos generados y se comprueba que deshacer las ediciones restaura el archivo byte por byte. La verificación no asegura que el juego acepte la partida.
- Probado a nivel de datos con guardados de PC y casos simulados. Falta probar la interfaz en distintos navegadores y comprobar los resultados dentro del juego. Se admiten archivos de más de 1 000 000 bytes y hasta 32 MiB con estructura compatible. No corrige horarios, rutas, misiones ni errores recurrentes.
- Para informar de un problema, indica la versión del juego, el navegador, el nombre interno y el mensaje de error. Evita publicar guardados, registros completos o rutas personales.

## English

This experimental, unofficial tool restores positions for supported NPCs, worker zombies and the Royal Services Box when both saved X/Y positions are (0, 0). Use **English** or **Español** at the top to switch languages without losing your selection. The page remembers your language if browser storage is available. The standalone HTML runs locally and makes no network requests.

1. Close the game and back up the entire save folder elsewhere.
2. Download and open `index.html` or use this link https://gamernyxta.github.io/Graveyard-Keeper-NPC-Rescue/. Set **Save slot** (default 1), then click **Choose folder**. Select the folder containing the active .dat file and its numbered backups. **Choose individual files** selects individual files instead.
3. Review the proposed changes. Choose **No changes** to skip any entry. Only use backups from the same playthrough. Zero coordinates can be intentional.
4. Click **Download copy**. Rename the download to the original slot filename, such as `1.dat`. Replace only that file while the game is closed. Keep the original backup.
5. Check the result in game before saving. Restore the original if needed.

Matching uses the internal name and ID. Both backup positions must agree. The Royal Services Box #13873 also has a built-in fallback at (1480, −1416). Other entries need a valid backup. This tool does not repair schedules or quests. Tested on save data and simulated failures only. Browser and in-game testing are still needed.
