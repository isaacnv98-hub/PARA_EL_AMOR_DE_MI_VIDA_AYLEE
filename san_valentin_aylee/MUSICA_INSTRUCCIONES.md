# 🎵 CÓMO AGREGAR TU CANCIÓN FAVORITA

## Opción 1: Usar una canción de tu computadora

1. **Consigue tu canción en formato MP3**
   - Puede ser cualquier canción romántica que te guste

2. **Renombra el archivo a `musica.mp3`**

3. **Coloca el archivo en la carpeta `Love_files/`**
   ```
   Love_files/
   ├── musica.mp3  ← AQUÍ
   ├── default.css
   ├── functions.js
   └── ...
   ```

4. **¡Listo!** Abre index.html y tu canción sonará automáticamente

## Opción 2: Usar música de YouTube

Si quieres usar una canción de YouTube:

1. Ve a un convertidor como:
   - https://ytmp3.cc
   - https://y2mate.com

2. Pega el link de YouTube de tu canción

3. Descarga el MP3

4. Renómbralo a `musica.mp3`

5. Ponlo en la carpeta `Love_files/`

## 🎶 Sugerencias de Canciones Románticas:

- **Perfect - Ed Sheeran**
- **All of Me - John Legend**
- **A Thousand Years - Christina Perri**
- **Thinking Out Loud - Ed Sheeran**
- **Say You Won't Let Go - James Arthur**
- **Beauty and the Beast - Ariana Grande & John Legend**
- **Can't Help Falling in Love - Elvis Presley**
- **Make You Feel My Love - Adele**

## 💡 Controles de Música:

- **Botón flotante (esquina inferior derecha):** Click para pausar/reproducir
- **Volumen:** Está configurado al 30% por defecto
- **Loop:** La canción se repite automáticamente

## ⚙️ Cambiar el volumen:

Si quieres cambiar el volumen, edita el archivo `index.html` y busca esta línea:

```javascript
music.volume = 0.3; // Volumen al 30%
```

Cambia `0.3` a:
- `0.5` = 50% de volumen
- `0.7` = 70% de volumen
- `1.0` = 100% de volumen

---

**Nota:** Algunos navegadores bloquean el autoplay. Si la música no suena automáticamente, solo haz click en el botón 🎵 en la esquina inferior derecha.
