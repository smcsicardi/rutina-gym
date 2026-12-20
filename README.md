# 💪 Mi Rutina

Página web estática para seguir una rutina full body de 3 días:

- Qué músculo trabaja cada ejercicio (principal y secundarios)
- Animación de ejemplo (fotos de inicio/fin alternadas) y link a videos de YouTube
- Registro de series, repeticiones y peso por día (se guarda en el navegador)
- Alternativas para cada ejercicio si no podés hacer el original
- Historial, gráficos de progreso y exportar/importar datos en JSON
- Sincronización opcional entre dispositivos con Supabase (login por magic link)

Sin frameworks: `index.html` + `data.js`. Se publica con GitHub Pages.

## Sincronización (opcional, Supabase)

La página sigue siendo estática en GitHub Pages (misma URL); el navegador habla directo con tu proyecto Supabase. El progreso se guarda en una tabla `progress` con Row Level Security: cada usuario solo puede leer/escribir su propia fila.

1. Creá un proyecto gratis en [supabase.com](https://supabase.com/dashboard).
2. En **SQL Editor** ejecutá [`supabase/schema.sql`](supabase/schema.sql).
3. En **Project Settings → API** copiá **Project URL** y la **anon / publishable key** (nunca la `service_role`).
4. En **Authentication → URL Configuration** poné como **Site URL** la URL de tu página (por ejemplo `https://tu-usuario.github.io/rutina-gym/`) y agregala también en **Redirect URLs**.
5. Recomendado: en **Authentication → Providers → Email** desactivá "Allow new users to sign up" una vez creado tu usuario, para que nadie más pueda registrarse.
6. En la página, pestaña **Historial → Sincronizar entre dispositivos**, pegá la URL y la anon key, guardá e iniciá sesión con tu email (magic link).

La anon key es pública por diseño; la seguridad la da RLS. Tus datos se siguen guardando en `localStorage` como respaldo offline.

## Fuente de imágenes

[free-exercise-db](https://github.com/yuhonas/free-exercise-db) — más de 800 ejercicios, dominio público (Unlicense).

## Editar la rutina

La rutina está en `tools/build.py` (lista `DAYS`). Después de cambiarla:

```bash
curl -sL -o /tmp/exercises.json https://raw.githubusercontent.com/yuhonas/free-exercise-db/main/dist/exercises.json
python3 tools/build.py /tmp/exercises.json > data.js
```
