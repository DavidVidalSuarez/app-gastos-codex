# EntreTodos

App de gastos compartidos de viaje construida con Codex para el canal IA en Serio (código de ejemplo).

## Probar la app

Abre `index.html` en tu navegador. Puedes explorar **Viaje de ejemplo** o pulsar **Nuevo viaje** para empezar con tus propios datos. Añade los nombres, registra un gasto y revisa **Quién paga a quién**. Usa **Copiar para WhatsApp** para compartir ese resumen con el grupo.

## Publicar gratis en GitHub Pages

1. Sube `index.html` a la raíz de la rama `main` de un repositorio público.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**. Selecciona **main** y **/ (root)** y pulsa **Save**.
4. Abre la dirección que aparece en **Settings → Pages** cuando termine el despliegue.

La app funciona con un único archivo, sin instalación ni dependencias. Los datos se guardan por navegador y dirección. Si pasas del archivo local a GitHub Pages, empezarás con los datos de ejemplo en la nueva dirección. El enlace publicado permite a cada persona usar su propia copia de la app. Para compartir las cuentas, copia el resumen.

## Cómo se hace el reparto

Cada gasto se divide en partes iguales entre las personas seleccionadas. Si sobran céntimos, se asignan uno a uno por orden de la lista. Añadir a alguien al viaje solo afecta a los gastos que se registren o editen después.

La app compara lo que ha pagado cada persona con lo que le corresponde. Busca el menor número de transferencias directas de quienes deben dinero a quienes lo tienen que recibir. El cálculo es exacto y puede tardar más en grupos grandes.
