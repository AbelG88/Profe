# Profe · Fútbol formativo

App web instalable (PWA) para profes de fútbol infantil. Funciona desde el celu, sin cuenta y sin conexión una vez cargada.

**Probala:** https://abelg88.github.io/Profe/

## Qué trae

- **120 fichas de ejercicios** con objetivo, edad, cantidad de jugadores, tiempo, espacio y material.
- **24 sesiones** armadas, con bloques y minutos.
- **40 charlas** de valores para el vestuario, cada una con una idea y una pregunta para el grupo.
- **Planificar**, **grupos** y **equipo** para organizar el trabajo de la semana.
- **Packs extra** (Adolescentes de alta exigencia, Pelota parada) que se suman desde la sección Packs.

## Cómo está hecha

HTML y JavaScript sin dependencias. El contenido vive en archivos JSON (`data.json`, `extra.json`, `packs/`) y las imágenes de los ejercicios en `pg/` e `img/`. Se publica con GitHub Pages.

Para probarla en tu compu, servila con cualquier servidor estático:

```bash
python3 -m http.server 8000
```

Parte de las apps de [Conurbia](https://apps.conurbia.ar).
