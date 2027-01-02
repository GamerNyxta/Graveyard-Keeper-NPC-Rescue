# Graveyard Keeper · Rescate de PNJ v7

[English](#english)

Si un personaje desapareció, esta herramienta comprueba si sus dos posiciones están en `(0, 0)`. Puedes usarla en el navegador o abrir `index.html` sin conexión. La partida se queda en tu equipo.

## Cómo usarla

1. Cierra el juego y guarda una copia de tu partida en otra carpeta.
2. Selecciona la ranura y pulsa **Elegir carpeta** para buscar también los respaldos. Si solo tienes el archivo de la partida, pulsa **Abrir .dat**.
3. Revisa los posibles atascos. Si un personaje está donde debe, elige **Sin cambios**. Pulsa su ID para ver las coordenadas.
4. Pulsa **Descargar copia**. Si juegas en la ranura 1, cambia el nombre de `1_reparado.dat` a `1.dat` y reemplaza solo ese archivo.
5. Abre el juego y comprueba el resultado antes de guardar. Si algo falla, vuelve a colocar el archivo original.

En Windows, pulsa **Win + R** y pega esta ruta.

```
%USERPROFILE%\AppData\LocalLow\Lazy Bear Games\Graveyard Keeper
```

## Respaldos

Horadric, el capitán, Vagner, el barón gitano, el leñador, siete guardias y la caja de servicios reales tienen un destino incluido. Para Gerry puedes elegir una posición manualmente. Estas coordenadas proceden de partidas de PC y pueden variar según la versión o la misión.

Para los zombis y los PNJ móviles necesitas un respaldo de la misma partida. Se busca primero en `.backup.1`, después en `.backup.2` y así sucesivamente. Un respaldo válido tiene prioridad sobre la posición fija.

**Sin este fallo** indica que el personaje no tiene las dos posiciones en cero. Puede estar ausente por su horario o por una misión.

## English

If a character goes missing, this tool checks whether both saved positions are `(0, 0)`. Use it in your browser or open `index.html` offline. Your save stays on your device.

1. Close the game and keep a copy of your save in another folder.
2. Select your slot and click **Choose folder** to include backups. If you only have your save file, click **Open .dat**.
3. Review the list. Choose **No changes** for anyone who is where they should be. Click an ID to see the coordinates.
4. Click **Download copy**. For slot 1, rename `1_repaired.dat` to `1.dat` and replace only that file.
5. Check the result in game before saving. Restore the original file if anything goes wrong.

On Windows, press **Win + R** and paste the path shown above.

Horadric, the captain, Vagner, the Gypsy Baron, the woodcutter, seven guards and the Royal Services Box have built-in destinations. Gerry has a manual option. These positions come from PC saves and may vary by quest or game version.

Zombies and moving NPCs need a backup from the same playthrough. The tool checks `.backup.1` first, then `.backup.2` and so on. A valid backup takes priority over a fixed position.

**Not affected** means the two saved positions are not both zero. A schedule or quest may still account for a missing character.
