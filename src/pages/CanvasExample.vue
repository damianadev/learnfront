<script setup>
import { onMounted } from 'vue';

onMounted(() => {

    const canvas = document.getElementById("basic");
    /** @type {CanvasRenderingContext2D} */
    const ctx = canvas.getContext("2d");

    ctx.fillStyle = "green";
    ctx.fillRect(10, 10, 150, 100);
    ctx.beginPath();
    ctx.arc(200, 200, 40, 0, 2 * Math.PI);
    ctx.stroke();
});

onMounted(() => {

    const canvas = document.getElementById("shapes")
    const ctx = canvas.getContext("2d");

    // Rectangles
    ctx.fillStyle = "green";
    ctx.fillRect(20, 20, 120, 80);
    ctx.strokeRect(160, 20, 120, 80);

    // Triangle
    ctx.beginPath();
    ctx.moveTo(350, 20);
    ctx.lineTo(420, 100);
    ctx.lineTo(280, 100);
    ctx.closePath();
    ctx.fill();

    // Lines
    ctx.beginPath();
    ctx.moveTo(20, 150);
    ctx.lineTo(150, 200);
    ctx.lineTo(250, 150);
    ctx.stroke();

    // Arcs
    ctx.beginPath();
    ctx.arc(350, 180, 50, 0, Math.PI);
    ctx.stroke();

    // Circle
    ctx.beginPath();
    ctx.arc(480, 180, 40, 0, 2 * Math.PI);
    ctx.stroke();

    // Quadratic Bezier curve
    ctx.beginPath();
    ctx.moveTo(550, 100);
    ctx.quadraticCurveTo(650, 10, 750, 100);
    ctx.stroke();

    // Cubic Bezier curve
    ctx.beginPath();
    ctx.moveTo(800, 100);
    ctx.bezierCurveTo(850, 10, 950, 200, 1000, 100);
    ctx.stroke();

    // Path2D rectangle
    const rectangle = new Path2D();
    rectangle.rect(20, 280, 120, 80);
    ctx.stroke(rectangle);

    // Path2D circle
    const circle = new Path2D();
    circle.arc(220, 320, 40, 0, 2 * Math.PI);
    ctx.fill(circle);
});

</script>
<template>
    <h1 class="title">Basic usage of canvas</h1>
    <canvas id="basic" width="1400" height="600"></canvas>

    <h1 class="title">Drawing shapes with canvas</h1>
    <canvas id="shapes" width="1400" height="600"></canvas>

</template>
<style scoped>
    canvas {
        border: 1px black solid;
    }
</style>