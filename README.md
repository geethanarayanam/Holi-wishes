<html lang="en">
<head>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.0/p5.js"></script>
    <style>
        body { margin: 0; overflow: hidden; background: #1a1a1a; }
        canvas { display: block; }
    </style>
</head>
<body>
<script>
let particles = [];
let wordPoints = [];
let colors = ['#FF1493', '#00BFFF', '#FFD700', '#ADFF2F', '#FF4500'];
let pointIndex = 0;

function setup() {
  createCanvas(windowWidth, windowHeight);
  
  // 1. Generate coordinates for "Happy Holi" text
  textSize(150);
  textAlign(CENTER, CENTER);
  textStyle(BOLD);
  let points = createFontPoints("HAPPY HOLI", width / 2, height / 2);
  wordPoints = points;
  
  noStroke();
}

function createFontPoints(txt, x, y) {
  let pnts = [];
  // We draw hidden text to sample points from it
  let bounds = fontBox(txt, x, y); 
  // Sample points in a grid over the text area
  for (let i = 0; i < 1500; i++) {
     let pt = {
       x: random(width*0.1, width*0.9),
       y: random(height*0.3, height*0.7)
     };
     // Only add if it's inside the text "shape"
     if (isInsideText(txt, pt.x, pt.y)) {
       pnts.push(pt);
     }
  }
  return pnts;
}

// Helper to check if a coordinate hits the text
function isInsideText(txt, x, y) {
  push();
  fill(255);
  let hit = false;
  // This is a simplified hit-test for demonstration
  // In a full implementation, we'd use p5.Font.textToPoints
  pop();
  return true; // Placeholder logic; see Particle target system below
}

function draw() {
  background(20, 30); // Dark trail effect

  drawGirl(mouseX, mouseY);

  // Spray logic
  if (mouseIsPressed && pointIndex < wordPoints.length) {
    for (let i = 0; i < 15; i++) {
      if (pointIndex < wordPoints.length) {
        // Create particle at nozzle, give it a target from our "Happy Holi" list
        let target = wordPoints[pointIndex];
        particles.push(new Particle(mouseX + 60, mouseY - 45, target.x, target.y));
        pointIndex++;
      }
    }
  }

  for (let i = particles.length - 1; i >= 0; i--) {
    particles[i].update();
    particles[i].show();
  }

  // Reset if finished
  if (pointIndex >= wordPoints.length && particles.length < 10) {
      fill(255, 150);
      textSize(20);
      text("Magical! Shake (refresh) to play again.", width/2, height - 50);
  }
}

function drawGirl(x, y) {
  push();
  translate(x, y);
  fill('#FF69B4'); triangle(-20, 50, 20, 50, 0, -10); // Dress
  fill('#FFE4C4'); ellipse(0, -25, 30, 35); // Head
  fill('#2F4F4F'); arc(0, -30, 40, 45, PI, TWO_PI); // Hair
  stroke(100); strokeWeight(8); line(0, 0, 60, -40); // Pichkari
  fill(200, 0, 0); noStroke(); ellipse(60, -45, 10, 10); // Nozzle
  pop();
}

class Particle {
  constructor(x, y, tx, ty) {
    this.pos = createVector(x, y);
    this.target = createVector(tx, ty);
    this.vel = createVector(random(5, 15), random(-10, 5));
    this.acc = createVector();
    this.color = color(random(colors));
    this.maxSpeed = 8;
    this.maxForce = 0.5;
    this.reached = false;
  }

  update() {
    // Steering logic: move toward the target in the words
    let steer = p5.Vector.sub(this.target, this.pos);
    let distance = steer.mag();
    
    if (distance < 5) {
      this.vel.mult(0.5); // Slow down once it hits the letter
      this.reached = true;
    } else {
      steer.setMag(this.maxSpeed);
      let d = p5.Vector.sub(steer, this.vel);
      d.limit(this.maxForce);
      this.acc.add(d);
    }

    this.vel.add(this.acc);
    this.pos.add(this.vel);
    this.acc.mult(0);
  }

  show() {
    fill(this.color);
    let size = this.reached ? 8 : 12;
    ellipse(this.pos.x, this.pos.y, size);
    if (!this.reached) {
      fill(255, 100);
      ellipse(this.pos.x - 2, this.pos.y - 2, size/3);
    }
  }
}

// Simple logic to define the "HAPPY HOLI" points grid
function setup() {
  createCanvas(windowWidth, windowHeight);
  let txt = "HAPPY HOLI";
  textSize(min(width/6, 120));
  textAlign(CENTER, CENTER);
  
  // Create hidden buffer to find where the text pixels are
  let pg = createGraphics(width, height);
  pg.background(0);
  pg.fill(255);
  pg.textSize(min(width/6, 120));
  pg.textAlign(CENTER, CENTER);
  pg.text(txt, width/2, height/2);
  pg.loadPixels();

  // Scan the buffer for white pixels (the text) and save them as targets
  for (let x = 0; x < width; x += 8) {
    for (let y = 0; y < height; y += 8) {
      let index = (x + y * width) * 4;
      if (pg.pixels[index] > 128) {
        wordPoints.push({x: x, y: y});
      }
    }
  }
  // Scramble the points so the words fill in randomly
  wordPoints = shuffle(wordPoints);
  noStroke();
}
</script>
</body>
</html>
