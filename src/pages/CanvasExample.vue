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

onMounted(() => {

    const canvas = document.getElementById("styles")
    const ctx = canvas.getContext("2d");

    // Colors
    ctx.fillStyle = "red";
    ctx.fillRect(20, 20, 100, 80);

    ctx.strokeStyle = "blue";
    ctx.lineWidth = 5;
    ctx.strokeRect(150, 20, 100, 80);

    // Transparency
    ctx.globalAlpha = 0.5;
    ctx.fillStyle = "green";
    ctx.fillRect(280, 20, 100, 80);
    ctx.globalAlpha = 1;

    // Line styles
    ctx.lineWidth = 8;
    ctx.lineCap = "round";
    ctx.strokeStyle = "black";

    ctx.beginPath();
    ctx.moveTo(20, 150);
    ctx.lineTo(150, 150);
    ctx.stroke();

    ctx.setLineDash([10, 5]);
    ctx.beginPath();
    ctx.moveTo(200, 150);
    ctx.lineTo(350, 150);
    ctx.stroke();

    // Line join
    ctx.setLineDash([]);
    ctx.lineJoin = "round";
    ctx.beginPath();
    ctx.moveTo(400, 180);
    ctx.lineTo(450, 120);
    ctx.lineTo(500, 180);
    ctx.stroke();

    // Linear gradient
    const gradient = ctx.createLinearGradient(550, 20, 700, 100);
    gradient.addColorStop(0, "red");
    gradient.addColorStop(0.5, "yellow");
    gradient.addColorStop(1, "blue");

    ctx.fillStyle = gradient;
    ctx.fillRect(550, 20, 150, 80);

    // Radial gradient
    const radial = ctx.createRadialGradient(800, 60, 5, 800, 60, 50);
    radial.addColorStop(0, "white");
    radial.addColorStop(1, "purple");

    ctx.fillStyle = radial;
    ctx.fillRect(730, 10, 140, 100);

    // Pattern
    const patternCanvas = document.createElement("canvas");
    patternCanvas.width = 20;
    patternCanvas.height = 20;

    const patternCtx = patternCanvas.getContext("2d");
    patternCtx.fillStyle = "orange";
    patternCtx.fillRect(0, 0, 10, 10);
    patternCtx.fillRect(10, 10, 10, 10);

    const pattern = ctx.createPattern(patternCanvas, "repeat");
    ctx.fillStyle = pattern;
    ctx.fillRect(900, 20, 150, 80);

    // Shadows
    ctx.shadowColor = "gray";
    ctx.shadowBlur = 10;
    ctx.shadowOffsetX = 8;
    ctx.shadowOffsetY = 8;

    ctx.fillStyle = "orange";
    ctx.fillRect(1100, 30, 100, 70);
});

</script>
<template>
    <h1 class="title">Basic usage of canvas</h1>
    <canvas id="basic" width="1400" height="600"></canvas>

    <h1 class="title">Drawing shapes with canvas</h1>
    <canvas id="shapes" width="1400" height="600"></canvas>

    <h1 class="title">Applying styles and colors</h1>
    <canvas id="styles" width="1400" height="600"></canvas>

</template>
<style scoped>
    canvas {
        border: 1px black solid;
    }
</style>