# ORL·TEST · Autoevaluación de Otorrinolaringología

Web de autoevaluación con preguntas redactadas a partir de los apuntes de 1.ª y 2.ª vuelta de la asignatura.

- **26 temas** en cuatro bloques: Rinología (1-5), Otología (6-15), Laringología (16-20) y Faringología y cuello (21-26).
- **598 preguntas**: 390 de test, 130 de respuesta corta y 78 de desarrollo (15 + 5 + 3 por tema).
- Test por tema, simulacro de examen con tiempo opcional y repaso de fallos.
- Cada corrección cita el tema y el apartado de los apuntes.

El progreso se guarda solo en tu navegador. No hay cuentas ni servidor. Para pasarlo a otro dispositivo, usa «Exportar progreso» e «Importar progreso».

## Abrirla en local

```bash
python3 -m http.server 8000
```

Después abre <http://localhost:8000>. Con doble clic en `index.html` no funciona, porque la página carga `preguntas.json` con `fetch`.

## Publicarla en GitHub Pages

1. Ve a **Settings → Pages**.
2. En *Source*, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.

El primer despliegue puede tardar unos minutos.

## Archivos

- `index.html`: la aplicación completa.
- `preguntas.json`: el banco de preguntas. No renumeres los identificadores (`t1-1`…): el progreso guardado depende de ellos.
- `progreso/importar.html`: página auxiliar para importar o exportar el progreso.
- `tests/`: comprobaciones.

```bash
node tests/validar_preguntas.mjs
python3 tests/test_navegacion_y_test_por_tema.py   # requiere Playwright
python3 tests/test_simulacro.py
python3 tests/test_simulacro_tiempo.py
```

Material de estudio personal. No sustituye a los apuntes ni a fuentes clínicas.
