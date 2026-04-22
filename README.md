# ADHD-Exclusive-Plant-Butler-ADHD-
当土壤湿度比较低的时候，交互界面的花瓣粒子，就会黯淡枯萎成小小的一堆，而当我浇水的时候，花朵的颜色就会变亮，缓慢变大，让我‘提前’看到这个植物开花的样子，给我的浇水增加一种正反馈的愉悦感。

# Processing sketch

、、、
import processing.serial.*;

Serial port;

float rawValue = 0;
float openProgress = 0;
boolean opened = false;

final float CLOSE_TH = 10;
final float OPEN_TH  = 1000;

int seed = 7;

void setup() {
  size(1000, 700, P2D);
  frameRate(60);
  smooth(8);

  println(Serial.list());
  String chosen = null;
  for (String p : Serial.list()) {
    String s = p.toLowerCase();
    if (s.contains("usbmodem") || s.contains("usbserial") || s.contains("wchusbserial")) {
      chosen = p;
      break;
    }
  }
  if (chosen == null) exit();

  port = new Serial(this, chosen, 9600);
  port.bufferUntil('\n');

  colorMode(HSB, 360, 100, 100, 100);
}

void draw() {
  background(230, 25, 6);

  if (!opened && rawValue >= OPEN_TH) opened = true;
  if (opened && rawValue <= CLOSE_TH) opened = false;

  float target = opened ? 1.0 : 0.0;
  openProgress = lerp(openProgress, target, 0.012);

  float t = frameCount * 0.01;
  float breathe = 0.92 + 0.08 * sin(t * 1.2);

  translate(width * 0.5, height * 0.52);

  drawGlow(openProgress, breathe);
  drawHydrangea(openProgress, t);

  resetMatrix();
  fill(0, 0, 100, 80);
  textSize(16);
  text("raw=" + nf(rawValue, 0, 0) + "  opened=" + opened + "  progress=" + nf(openProgress, 0, 2), 18, 28);
}

void drawGlow(float p, float breathe) {
  blendMode(ADD);
  noStroke();
  float r = lerp(40, 260, p) * breathe;
  for (int i = 0; i < 6; i++) {
    float a = 18 - i * 3;
    fill(200, 70, 90, a);
    ellipse(0, 0, r * (1.0 + i * 0.22), r * (1.0 + i * 0.22));
  }
  blendMode(BLEND);
}

void drawHydrangea(float p, float t) {
  randomSeed(seed);

  int florets = int(lerp(20, 160, p));
  float baseR = lerp(25, 210, p);
  float wobble = lerp(0.0, 12.0, p);

  for (int i = 0; i < florets; i++) {
    float u = random(1);
    float v = random(1);
    float theta = TWO_PI * u;
    float phi = acos(2 * v - 1);

    float rr = baseR * pow(random(1), 0.65);

    float x = cos(theta) * sin(phi) * rr;
    float y = sin(theta) * sin(phi) * rr;

    float n = noise(i * 0.03, t * 0.6);
    x += (n - 0.5) * wobble;
    y += (noise(i * 0.03 + 9.1, t * 0.6) - 0.5) * wobble;

    float size = lerp(6, 22, p) * (0.65 + 0.7 * random(1));
    float hue = lerp(185, 215, n);
    float sat = lerp(35, 75, p);
    float bri = lerp(45, 95, p);

    drawFloret(x, y, size, hue, sat, bri, 85);
  }
}

void drawFloret(float x, float y, float s, float h, float sat, float bri, float alpha) {
  pushMatrix();
  translate(x, y);
  float rot = noise(x * 0.01, y * 0.01) * TWO_PI;
  rotate(rot);

  blendMode(ADD);
  noStroke();
  fill(h, sat, bri, alpha * 0.35);
  ellipse(0, 0, s * 2.2, s * 2.2);
  blendMode(BLEND);

  noStroke();
  fill(h, sat, bri, alpha);
  for (int k = 0; k < 4; k++) {
    float a = HALF_PI * k;
    float px = cos(a) * s * 0.55;
    float py = sin(a) * s * 0.55;
    ellipse(px, py, s * 1.05, s * 1.05);
  }

  fill(h + 10, sat * 0.6, min(100, bri + 10), alpha);
  ellipse(0, 0, s * 0.55, s * 0.55);
  popMatrix();
}

void serialEvent(Serial p) {
  String line = p.readStringUntil('\n');
  if (line == null) return;
  line = trim(line);

  String digits = "";
  for (int i = 0; i < line.length(); i++) {
    char c = line.charAt(i);
    if ((c >= '0' && c <= '9') || c == '.' || c == '-') digits += c;
    else if (digits.length() > 0) break;
  }
  if (digits.length() == 0) return;

  try {
    rawValue = float(digits);
  } catch(Exception e) {
  }
}
、、、
