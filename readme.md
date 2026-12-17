# Start

## Canvas 

Failis CanvasExample.vue kasutasin iga teema jaoks eraldi `<canvas>` elementi ja onMounted() funktsiooni.

## Canvas optimeerimine

- **Kasuta `requestAnimationFrame()` meetodit** – Kasutasin seda animatsioonide tegemiseks, et need töötaksid sujuvalt.

- **Kasuta `clearRect()` meetodit** – Kasutasin seda eelmise kaadri kustutamiseks enne uue joonistamist.

- **Peata animatsioonid, kui neid enam vaja ei ole** – Kasutasin `onUnmounted()` ja `cancelAnimationFrame()` meetodeid, et animatsioonid lehelt lahkumisel peatada.


## In this project
- Bun
- Vite
- Vue
- Sass
- Bulma
- vue-router
- axios