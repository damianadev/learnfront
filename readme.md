# Start

## Canvas 

Failis CanvasExample.vue kasutasin iga teema jaoks eraldi `<canvas>` elementi ja onMounted() funktsiooni.

## Canvas optimeerimine

- Kasutasin requestAnimationFrame() meetodit, et animatsioonid töötaksid sujuvalt.
- Kasutasin clearRect() meetodit, et kustutada eelmine kaader enne uue joonistamist.
- Kasutasin onUnmounted() ja cancelAnimationFrame() meetodeid, et peatada animatsioonid lehelt lahkumisel.

## In this project
- Bun
- Vite
- Vue
- Sass
- Bulma
- vue-router
- axios