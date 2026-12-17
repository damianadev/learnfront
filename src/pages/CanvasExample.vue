<script setup>
import { onMounted, onUnmounted } from 'vue';
import Btn from '../components/Btn.vue';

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

    const canvas = document.getElementById("shapes");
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

    const canvas = document.getElementById("styles");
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

onMounted(() => {
    const canvas = document.getElementById("text");
    const ctx = canvas.getContext("2d");

    // fillText
    ctx.font = "40px Arial";
    ctx.fillStyle = "blue";
    ctx.fillText("Hello Canvas!", 20, 60);

    // strokeText
    ctx.font = "40px Arial";
    ctx.strokeStyle = "red";
    ctx.lineWidth = 2;
    ctx.strokeText("Hello Canvas!", 20, 130);

    // Different fonts
    ctx.fillStyle = "black";
    ctx.font = "30px Arial";
    ctx.fillText("Arial font", 20, 200);

    ctx.font = "italic 30px Georgia";
    ctx.fillText("Georgia italic", 20, 250);

    ctx.font = "bold 30px monospace";
    ctx.fillText("Monospace bold", 20, 300);

    // Text alignment
    ctx.font = "25px Arial";
    ctx.textAlign = "left";
    ctx.fillText("Left", 300, 100);

    ctx.textAlign = "center";
    ctx.fillText("Center", 400, 100);

    ctx.textAlign = "right";
    ctx.fillText("Right", 500, 100);

    // Text baseline
    ctx.textAlign = "left";
    ctx.font = "25px Arial";

    ctx.textBaseline = "top";
    ctx.fillText("Top", 700, 50);

    ctx.textBaseline = "middle";
    ctx.fillText("Middle", 700, 120);

    ctx.textBaseline = "bottom";
    ctx.fillText("Bottom", 700, 190);

    // Direction
    ctx.direction = "ltr";
    ctx.fillText("Left to right", 950, 100);

    ctx.direction = "rtl";
    ctx.fillText("Right to left", 950, 150);

    // Measure text
    ctx.direction = "ltr";
    ctx.font = "30px Arial";

    const text = "Measure this text";
    const textWidth = ctx.measureText(text).width;

    ctx.fillText(text, 20, 400);

    ctx.font = "20px Arial";
    ctx.fillText("Text width: " + textWidth.toFixed(2) + " px", 20, 440);
});

onMounted(() => {
    const canvas = document.getElementById("images");
    const ctx = canvas.getContext("2d");

    const img = new Image();
    img.src = "/dog.jpg";

    img.onload = () => {
        // Original image
        ctx.drawImage(img, 20, 20);

        // Scaled image
        ctx.drawImage(img, 600, 20, 200, 150);

        // Cropped image
        ctx.drawImage(
            img,
            100, 100, 200, 150,
            900, 20, 200, 150
        );
    };
});

onMounted(() => {
    const canvas = document.getElementById("transformations");
    const ctx = canvas.getContext("2d");

    // Save and restore
    ctx.fillStyle = "black";
    ctx.fillRect(20, 20, 120, 120);

    ctx.save();

    ctx.fillStyle = "blue";
    ctx.fillRect(40, 40, 120, 120);

    ctx.save();

    ctx.fillStyle = "white";
    ctx.globalAlpha = 0.5;
    ctx.fillRect(60, 60, 120, 120);

    ctx.restore();
    ctx.fillRect(80, 80, 60, 60);

    ctx.restore();

    // Translate
    ctx.save();
    ctx.translate(300, 30);
    ctx.fillStyle = "green";
    ctx.fillRect(0, 0, 100, 100);
    ctx.restore();

    // Rotate
    ctx.save();
    ctx.translate(550, 100);
    ctx.rotate((Math.PI / 180) * 45);
    ctx.fillStyle = "red";
    ctx.fillRect(-50, -50, 100, 100);
    ctx.restore();

    // Scale
    ctx.save();
    ctx.translate(700, 30);
    ctx.scale(1.5, 1.5);
    ctx.fillStyle = "purple";
    ctx.fillRect(0, 0, 100, 70);
    ctx.restore();
});


onMounted(() => {
    const canvas = document.getElementById("compositing");
    const ctx = canvas.getContext("2d");

    // globalCompositeOperation
    ctx.fillStyle = "blue";
    ctx.fillRect(30, 30, 200, 150);

    // Remove a circle from the blue rectangle
    ctx.globalCompositeOperation = "destination-out";

    ctx.beginPath();
    ctx.arc(130, 105, 50, 0, Math.PI * 2);
    ctx.fill();

    // Reset compositing mode
    ctx.globalCompositeOperation = "source-over";

    // Clipping
    ctx.save();

    // Create a circular clipping area
    ctx.beginPath();
    ctx.arc(450, 105, 80, 0, Math.PI * 2);
    ctx.clip();

    // Draw gradient background inside the circle
    const gradient = ctx.createLinearGradient(370, 25, 530, 185);
    gradient.addColorStop(0, "darkblue");
    gradient.addColorStop(1, "lightblue");

    ctx.fillStyle = gradient;
    ctx.fillRect(370, 25, 160, 160);

    // Draw stars inside the circle
    for (let i = 0; i < 30; i++) {
        const x = 370 + Math.random() * 160;
        const y = 25 + Math.random() * 160;

        ctx.fillStyle = "white";
        ctx.beginPath();
        ctx.arc(x, y, 2, 0, Math.PI * 2);
        ctx.fill();
    }

    ctx.restore();
});

let solarAnimationId;

onMounted(() => {
    const canvas = document.getElementById("solar-system");
    const ctx = canvas.getContext("2d");

    let angle = 0;

    function draw() {
        // Clear canvas
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Save canvas state
        ctx.save();

        // Move origin to the center
        ctx.translate(700, 300);

        // Draw the Sun
        ctx.beginPath();
        ctx.fillStyle = "orange";
        ctx.arc(0, 0, 50, 0, Math.PI * 2);
        ctx.fill();

        // Draw Earth's orbit
        ctx.beginPath();
        ctx.strokeStyle = "gray";
        ctx.arc(0, 0, 200, 0, Math.PI * 2);
        ctx.stroke();

        // Move Earth around the Sun
        ctx.rotate(angle);
        ctx.translate(200, 0);

        // Draw Earth
        ctx.beginPath();
        ctx.fillStyle = "blue";
        ctx.arc(0, 0, 25, 0, Math.PI * 2);
        ctx.fill();

        // Draw Moon's orbit
        ctx.beginPath();
        ctx.strokeStyle = "lightgray";
        ctx.arc(0, 0, 50, 0, Math.PI * 2);
        ctx.stroke();

        // Move Moon around Earth
        ctx.rotate(angle * 3);
        ctx.translate(50, 0);

        // Draw Moon
        ctx.beginPath();
        ctx.fillStyle = "white";
        ctx.arc(0, 0, 10, 0, Math.PI * 2);
        ctx.fill();

        // Restore canvas state
        ctx.restore();

        // Increase animation angle
        angle += 0.01;

        // Request next animation frame
        solarAnimationId = requestAnimationFrame(draw);
    }

    draw();
});

// Stop animation when leaving the page
onUnmounted(() => {
    cancelAnimationFrame(solarAnimationId);
});

let advancedBallAnimationId;
let advancedBallCanvas;
let advancedBallMouseMove;
let advancedBallClick;

onMounted(() => {
    const canvas = document.getElementById("bouncing-ball");
    const ctx = canvas.getContext("2d");

    advancedBallCanvas = canvas;

    let running = false;

    const ball = {
        x: 100,
        y: 100,
        vx: 5,
        vy: 1,
        radius: 25,
        color: "blue",

        draw() {
            ctx.beginPath();
            ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
            ctx.closePath();
            ctx.fillStyle = this.color;
            ctx.fill();
        }
    };

    function draw() {
        // Create trailing effect
        ctx.fillStyle = "rgba(255, 255, 255, 0.3)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // Draw the ball
        ball.draw();

        // Update position
        ball.x += ball.vx;
        ball.y += ball.vy;

        // Add acceleration
        ball.vy *= 0.99;
        ball.vy += 0.25;

        // Bounce from top and bottom
        if (
            ball.y + ball.vy > canvas.height - ball.radius ||
            ball.y + ball.vy < ball.radius
        ) {
            ball.vy = -ball.vy * 0.8;
        }

        // Bounce from left and right
        if (
            ball.x + ball.vx > canvas.width - ball.radius ||
            ball.x + ball.vx < ball.radius
        ) {
            ball.vx = -ball.vx * 0.8;
        }

        advancedBallAnimationId = requestAnimationFrame(draw);
    }

    // Move the ball with the mouse
    advancedBallMouseMove = (e) => {
        if (!running) {
            const rect = canvas.getBoundingClientRect();

            ball.x = (e.clientX - rect.left) * (canvas.width / rect.width);
            ball.y = (e.clientY - rect.top) * (canvas.height / rect.height);

            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ball.draw();
        }
    };

    // Release the ball with a click
    advancedBallClick = () => {
        if (!running) {
            running = true;
            advancedBallAnimationId = requestAnimationFrame(draw);
        }
    };

    canvas.addEventListener("mousemove", advancedBallMouseMove);
    canvas.addEventListener("click", advancedBallClick);

    // Draw the ball initially
    ball.draw();
});

// Stop animation and remove events when leaving the page
onUnmounted(() => {
    cancelAnimationFrame(advancedBallAnimationId);

    if (advancedBallCanvas) {
        advancedBallCanvas.removeEventListener("mousemove", advancedBallMouseMove);
        advancedBallCanvas.removeEventListener("click", advancedBallClick);
    }
});


onMounted(() => {
    const canvas = document.getElementById("pixel-canvas");
    const ctx = canvas.getContext("2d");

    const img = new Image();
    img.src = "/dog.jpg";

    img.onload = () => {
        // Draw original image
        ctx.drawImage(img, 0, 0, 600, 400);

        // Save original pixel data
        const originalImage = ctx.getImageData(0, 0, 600, 400);

        // Grayscale
        function grayscale() {
            const imageData = ctx.createImageData(originalImage);
            const data = imageData.data;

            for (let i = 0; i < data.length; i += 4) {
                const average = (
                    originalImage.data[i] +
                    originalImage.data[i + 1] +
                    originalImage.data[i + 2]
                ) / 3;

                data[i] = average;
                data[i + 1] = average;
                data[i + 2] = average;
                data[i + 3] = originalImage.data[i + 3];
            }

            ctx.putImageData(imageData, 0, 0);
        }

        // Invert colors
        function invert() {
            const imageData = ctx.createImageData(originalImage);
            const data = imageData.data;

            for (let i = 0; i < data.length; i += 4) {
                data[i] = 255 - originalImage.data[i];
                data[i + 1] = 255 - originalImage.data[i + 1];
                data[i + 2] = 255 - originalImage.data[i + 2];
                data[i + 3] = originalImage.data[i + 3];
            }

            ctx.putImageData(imageData, 0, 0);
        }

        // Original image
        function original() {
            ctx.putImageData(originalImage, 0, 0);
        }

        // Connect buttons
        document.getElementById("original-btn").addEventListener("click", original);
        document.getElementById("grayscale-btn").addEventListener("click", grayscale);
        document.getElementById("invert-btn").addEventListener("click", invert);
    };
});

</script>
<template>
    <h1 class="title">Basic usage of canvas</h1>
    <canvas id="basic" width="1400" height="600"></canvas>

    <h1 class="title">Drawing shapes with canvas</h1>
    <canvas id="shapes" width="1400" height="600"></canvas>

    <h1 class="title">Applying styles and colors</h1>
    <canvas id="styles" width="1400" height="600"></canvas>

    <h1 class="title">Drawing text</h1>
    <canvas id="text" width="1400" height="600"></canvas>

    <h1 class="title">Using images</h1>
    <canvas id="images" width="1400" height="600"></canvas>

    <h1 class="title">Transformations</h1>
    <canvas id="transformations" width="1400" height="600"></canvas>

    <h1 class="title">Compositing and clipping</h1>
    <canvas id="compositing" width="1400" height="600"></canvas>

    <h1 class="title">Basic animations</h1>
    <canvas id="solar-system" width="1400" height="600"></canvas>

    <h1 class="title">Advanced animations - Bouncing ball</h1>
    <p>Move the ball with your mouse and click to release it.</p>
    <canvas id="bouncing-ball" width="1400" height="600"></canvas>

    <h1 class="title">Pixel manipulation</h1>
    <canvas id="pixel-canvas" width="1400" height="600"></canvas>

    <div>
        <Btn id="original-btn" color="info">Original</Btn>
        <Btn id="grayscale-btn" color="info">Grayscale</Btn>
        <Btn id="invert-btn" color="info">Invert colors</Btn>
    </div>

</template>
<style scoped>
    canvas {
        border: 1px black solid;
    }
</style>