<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Agam Pratap Singh | Developer Portfolio</title>
<meta name="claude:search" content="A developer portfolio with an interactive 3D wireframe core and particle field behind frosted-glass sections. Visitors read about the developer, browse skills and projects, and get in touch. Futuristic look with switchable accent colors.">
<meta name="description" content="Portfolio of Agam Pratap Singh, B.Tech CSE student at AKTU (IMS Engineering College): projects, skills and contact.">
<link rel="canonical" href="https://agampratapsi-blip.github.io/">
<meta property="og:type" content="website">
<meta property="og:title" content="Agam Pratap Singh | Developer Portfolio">
<meta property="og:description" content="Portfolio of Agam Pratap Singh, B.Tech CSE student at AKTU (IMS Engineering College): projects, skills and contact.">
<meta property="og:url" content="https://agampratapsi-blip.github.io/">
<link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@600;700&family=Manrope:wght@400;600&display=swap" rel="stylesheet">
<style>
/* ---------- Theme tokens (light default, dark override) ---------- */
:root{color-scheme:light;--bg:#eef2fb;--text:#10172b;--muted:#48526e;--glass:rgba(255,255,255,.55);--line:rgba(30,45,90,.18);--accent:#0a7069}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#060915;--text:#eaf0ff;--muted:#a3aecb;--glass:rgba(16,24,48,.42);--line:rgba(160,190,255,.18);--accent:#35f2e0}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#060915;--text:#eaf0ff;--muted:#a3aecb;--glass:rgba(16,24,48,.42);--line:rgba(160,190,255,.18);--accent:#35f2e0}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:90px}
body{background:var(--bg);color:var(--text);font:400 1rem/1.7 Manrope,system-ui,sans-serif;overflow-x:hidden}
h1,h2,h3,.logo{font-family:'Chakra Petch',system-ui,sans-serif;line-height:1.15}
a{color:inherit;text-decoration:none}
[hidden]{display:none!important}
a:focus-visible,button:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
#bg{position:fixed;inset:0;width:100%;height:100%;z-index:-1;display:block}

/* ---------- Glass surfaces ---------- */
.glass{background:var(--glass);border:1px solid var(--line);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border-radius:20px}

/* ---------- Navigation ---------- */
nav{position:sticky;top:12px;z-index:10;width:min(1100px,94%);margin:12px auto 0;padding:10px 18px;display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between}
.logo{font-size:1.15rem}
.links{display:flex;gap:22px}
.links a:hover{color:var(--accent)}
.tools{display:flex;gap:8px}
button,.btn{font:600 .9rem Manrope,system-ui,sans-serif;cursor:pointer;color:var(--text);background:transparent;border:1px solid var(--line);border-radius:10px;padding:8px 14px;transition:transform .2s,border-color .2s;display:inline-block}
button:hover,.btn:hover{border-color:var(--accent);transform:translateY(-2px)}
.btn.solid{background:var(--accent);border-color:var(--accent);color:var(--bg)}

/* ---------- Layout ---------- */
main,footer{width:min(1100px,92%);margin:auto}
section{padding:80px 0}
h2{font-size:clamp(1.8rem,4vw,2.5rem);margin-bottom:28px}
.hero{min-height:calc(100vh - 80px);display:flex;flex-direction:column;justify-content:center;align-items:flex-start;padding:40px 0}
h1{font-size:clamp(2.6rem,7vw,5rem);max-width:12ch}
.role{font-size:clamp(1.1rem,2.6vw,1.6rem);color:var(--accent);min-height:2.2em;margin:14px 0}
.role::after{content:"|";animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.intro{color:var(--muted);max-width:46ch;margin-bottom:28px}
.row{display:flex;flex-wrap:wrap;gap:12px}
.about{padding:32px;max-width:760px}
.about p+p{margin-top:14px}
.grid{display:grid;gap:20px;grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
.card{padding:26px}
#projectGrid{grid-template-columns:repeat(auto-fill,minmax(min(100%,340px),1fr))}

/* ---------- 3D tilt elements ---------- */
.tilt{transform-style:preserve-3d;transition:transform .18s ease-out,border-color .2s,box-shadow .2s;will-change:transform}
.tilt:hover{border-color:var(--accent);box-shadow:0 18px 40px -18px var(--accent)}
.badges{display:flex;flex-wrap:wrap;gap:10px;margin-top:16px}
.badge{padding:9px 15px;border:1px solid var(--line);border-radius:12px;font-weight:600;font-size:.9rem}
.project{display:flex;flex-direction:column;gap:14px}
.project>*{transform:translateZ(24px)}
.project p{color:var(--muted);flex:1}
.tags{display:flex;flex-wrap:wrap;gap:6px}
.tags span{font-size:.78rem;padding:2px 10px;border-radius:99px;border:1px solid var(--line);color:var(--accent)}

/* ---------- Footer, toast, reveal ---------- */
.contact{padding:36px;text-align:center}
.contact .row{justify-content:center;margin-top:22px}
footer{padding:20px 0 40px;text-align:center;color:var(--muted);font-size:.9rem}
#toast{position:fixed;left:50%;bottom:24px;transform:translate(-50%,150%);opacity:0;padding:12px 20px;transition:.35s;z-index:20;pointer-events:none;white-space:nowrap}
#toast.show{transform:translate(-50%,0);opacity:1}
.reveal{opacity:0;transform:translateY(24px);transition:opacity .6s,transform .6s}
.reveal.in{opacity:1;transform:none}

/* ---------- WebGL fallback: lightweight CSS rings ---------- */
.no-webgl body::before{content:"";position:fixed;z-index:-1;width:60vmin;height:60vmin;right:8%;top:22%;border-radius:50%;border:2px dashed var(--accent);box-shadow:0 0 80px -20px var(--accent),inset 0 0 80px -20px var(--accent);opacity:.45;animation:spin 30s linear infinite}
.no-webgl #bg{display:none}
@keyframes spin{to{transform:rotate(360deg)}}

@media (max-width:700px){
  .links{order:3;width:100%;justify-content:space-between}
  .hero{justify-content:flex-end}
  .about,.contact,.card{padding:22px}
  .logo{font-size:.95rem}
  .tools button{padding:6px 9px;font-size:.78rem}
}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  *{animation:none!important;transition:none!important}
}
</style>
</head>
<body>
<canvas id="bg" aria-hidden="true"></canvas>

<nav class="glass">
  <a href="#home" class="logo" data-name>Agam Pratap Singh</a>
  <div class="links"><a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#contact">Contact</a></div>
  <div class="tools">
    <button id="speedBtn">Speed 1x</button>
    <button id="accentBtn" aria-label="Change accent color">Accent</button>
  </div>
</nav>

<main>
  <section class="hero" id="home">
    <h1>Hi, I’m <span data-name>Agam Pratap Singh</span></h1>
    <p class="role" id="typed"></p>
    <p class="intro">I build things for the web and enjoy turning tricky problems into clean, working code.</p>
    <div class="row">
      <a class="btn solid" data-github target="_blank" rel="noopener">View GitHub</a>
      <a class="btn glass" href="#contact">Contact Me</a>
    </div>
  </section>

  <section id="about" class="reveal">
    <h2>About me</h2>
    <div class="glass about">
      <p>I am a B.Tech Computer Science and Engineering student at AKTU (IMS Engineering College) driven by a curiosity for how intelligent systems and modern web technologies intersect. Rather than just studying theory, I focus on learning by building—developing hands-on projects that sharpen my algorithmic problem-solving, full-stack development, and applied AI skills.</p>
      <p>From designing structured prompt workflows to building responsive user interfaces, I enjoy taking ideas from rough concepts to working software. My goal is to land an AI Solutions, Prompt Engineering, or Software Developer Internship where I can collaborate with experienced teams, ship production-grade features, and continuously push my engineering capabilities forward.</p>
    </div>
  </section>

  <section id="skills" class="reveal">
    <h2>Tech stack and skills</h2>
    <div class="grid" id="skillGrid"></div>
  </section>

  <section id="projects" class="reveal">
    <h2>Featured projects</h2>
    <div class="grid" id="projectGrid"></div>
  </section>

  <section id="contact" class="reveal">
    <div class="glass contact">
      <h2>Let’s build something</h2>
      <p>Open to internships, collaborations and interesting problems.</p>
      <div class="row">
        <a class="btn" data-github target="_blank" rel="noopener">GitHub</a>
        <a class="btn" id="linkedin" target="_blank" rel="noopener">LinkedIn</a>
        <a class="btn" id="mail">Gmail</a>
        <button class="btn solid" id="copyBtn">Copy Email</button>
      </div>
    </div>
  </section>
</main>
<footer>© <span id="year"></span> <span data-name>Agam Pratap Singh</span></footer>
<div id="toast" class="glass" role="status" aria-live="polite"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
/* ================= EDIT YOUR DETAILS HERE ================= */
const CONFIG = {
  name: "Agam Pratap Singh",
  roles: ["Software Developer", "Prompt Engineering Enthusiast", "AI Solutions Builder"],
  github: "https://github.com/agampratapsi-blip",
  linkedin: "https://www.linkedin.com/in/your-profile",
  email: "agampratapsi@gmail.com",
  skills: {
    "AI skills": ["Prompt Engineering", "Prompt Workflows", "Applied AI"],
    "Programming languages": ["C", "C++", "Java", "Python", "JavaScript"],
    "Web technologies": ["HTML5", "CSS3", "React", "Node.js", "Three.js"],
    "Developer tools": ["Git", "GitHub", "VS Code", "Postman", "Linux"]
  },
  // Add more projects as extra entries in this list
  projects: [
    { title: "Sentinel: Captain America 3D Browser Game",
      desc: "Fan-made 3D game: leap across a city, throw a ricocheting shield and play combat, boss and time-trial modes.",
      tags: ["WebGL", "JavaScript", "Tailwind CSS"],
      demo: "https://agampratapsi-blip.github.io/captain-america-sentinel/",
      repo: "https://github.com/agampratapsi-blip/captain-america-sentinel" }
  ]
};

/* ================= Render content ================= */
const $ = s => document.querySelector(s);
const $$ = s => document.querySelectorAll(s);
const calm = matchMedia("(prefers-reduced-motion: reduce)").matches;

$$("[data-name]").forEach(el => el.textContent = CONFIG.name);
$$("[data-github]").forEach(el => el.href = CONFIG.github);
$("#linkedin").href = CONFIG.linkedin;
// Hidden until a real LinkedIn URL is set in CONFIG
$("#linkedin").hidden = CONFIG.linkedin.includes("your-profile");
// Computers open Gmail compose in a new tab; phones use the mail app
if (matchMedia("(pointer: fine)").matches) {
  $("#mail").href = "https://mail.google.com/mail/?view=cm&fs=1&to=" + encodeURIComponent(CONFIG.email);
  $("#mail").target = "_blank";
} else $("#mail").href = "mailto:" + CONFIG.email;
$("#year").textContent = new Date().getFullYear();
document.title = CONFIG.name + " | Developer Portfolio";

$("#skillGrid").innerHTML = Object.entries(CONFIG.skills).map(([group, list]) =>
  `<div class="glass card"><h3>${group}</h3><div class="badges">${list.map(s => `<span class="badge tilt">${s}</span>`).join("")}</div></div>`
).join("");

$("#projectGrid").innerHTML = CONFIG.projects.map(p =>
  `<article class="glass card project tilt">
     <h3>${p.title}</h3><p>${p.desc}</p>
     <div class="tags">${p.tags.map(t => `<span>${t}</span>`).join("")}</div>
     <div class="row"><a class="btn solid" href="${p.demo}" target="_blank" rel="noopener">Live Demo</a><a class="btn" href="${p.repo}" target="_blank" rel="noopener">GitHub Repo</a></div>
   </article>`
).join("");

/* ================= Typing animation ================= */
let role = 0, chars = 0, deleting = false;
function type() {
  const word = CONFIG.roles[role];
  chars += deleting ? -1 : 1;
  $("#typed").textContent = word.slice(0, chars);
  let wait = deleting ? 40 : 90;
  if (!deleting && chars === word.length) { deleting = true; wait = 1400; }
  else if (deleting && chars === 0) { deleting = false; role = (role + 1) % CONFIG.roles.length; wait = 300; }
  setTimeout(type, wait);
}
calm ? $("#typed").textContent = CONFIG.roles.join(", ") : type();

/* ================= 3D tilt on hover (mouse only) ================= */
$$(".tilt").forEach(el => {
  el.addEventListener("pointermove", e => {
    if (e.pointerType !== "mouse" || calm) return;
    const r = el.getBoundingClientRect();
    const x = (e.clientX - r.left) / r.width - .5;
    const y = (e.clientY - r.top) / r.height - .5;
    const max = el.classList.contains("badge") ? 30 : 10;
    el.style.transform = `perspective(800px) rotateX(${-y * max}deg) rotateY(${x * max}deg) translateY(-4px)`;
  });
  el.addEventListener("pointerleave", () => el.style.transform = "");
});

/* ================= Scroll reveal ================= */
if ("IntersectionObserver" in window) {
  const io = new IntersectionObserver(list => list.forEach(en => {
    if (en.isIntersecting) { en.target.classList.add("in"); io.unobserve(en.target); }
  }), { threshold: .08 });
  $$(".reveal").forEach(el => io.observe(el));
} else $$(".reveal").forEach(el => el.classList.add("in"));

/* ================= Copy email + toast ================= */
let toastTimer;
function toast(msg) {
  const t = $("#toast");
  t.textContent = msg;
  t.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => t.classList.remove("show"), 2200);
}
$("#copyBtn").addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(CONFIG.email);
    toast("Email copied");
  } catch {
    // Fallback for browsers that block the Clipboard API
    const box = document.createElement("textarea");
    box.value = CONFIG.email;
    document.body.appendChild(box);
    box.select();
    const ok = document.execCommand("copy");
    box.remove();
    toast(ok ? "Email copied" : "Copy failed: " + CONFIG.email);
  }
});

/* ================= Accent + speed controls ================= */
const ACCENTS = [["#0a7069", "#35f2e0"], ["#6b32d1", "#b18cff"], ["#a24b06", "#ffb547"], ["#b8185f", "#ff6fae"]];
const darkQuery = matchMedia("(prefers-color-scheme: dark)");
const SPEEDS = [1, 2.5, 0];
let accent = 0, speed = calm ? 0 : 1, speedIndex = calm ? 2 : 0;
const materials = []; // Three.js materials that follow the accent colour

const isDark = () => (document.documentElement.dataset.theme || (darkQuery.matches ? "dark" : "light")) === "dark";
new MutationObserver(() => applyTheme()).observe(document.documentElement, { attributeFilter: ["data-theme"] });
function applyTheme() {
  const color = ACCENTS[accent][isDark() ? 1 : 0];
  document.documentElement.style.setProperty("--accent", color);
  materials.forEach(m => m.color.set(color));
}
$("#accentBtn").onclick = () => { accent = (accent + 1) % ACCENTS.length; applyTheme(); };
darkQuery.addEventListener("change", applyTheme);

const speedLabel = () => $("#speedBtn").textContent = speed ? `Speed ${speed}x` : "Paused";
$("#speedBtn").onclick = () => { speedIndex = (speedIndex + 1) % SPEEDS.length; speed = SPEEDS[speedIndex]; speedLabel(); };
speedLabel();

/* ================= Three.js scene ================= */
function initScene() {
  const mobile = innerWidth < 700;
  const renderer = new THREE.WebGLRenderer({ canvas: $("#bg"), antialias: !mobile, alpha: true });
  renderer.setPixelRatio(Math.min(devicePixelRatio, mobile ? 1.5 : 2));

  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(55, 1, .1, 100);
  camera.position.z = 7;

  // Helper: create a material and register it for accent changes
  const mat = (Type, opts) => {
    const m = new Type({ transparent: true, ...opts });
    m.userData.base = m.opacity;
    materials.push(m);
    return m;
  };

  // Cyber core: outer wireframe, glowing vertices, inner crystal, two rings
  const core = new THREE.Group();
  const shell = new THREE.IcosahedronGeometry(1.7, 1);
  const outer = new THREE.LineSegments(new THREE.WireframeGeometry(shell), mat(THREE.LineBasicMaterial, { opacity: .55 }));
  const nodes = new THREE.Points(shell, mat(THREE.PointsMaterial, { size: .08 }));
  const inner = new THREE.Mesh(new THREE.IcosahedronGeometry(.8, 0), mat(THREE.MeshBasicMaterial, { wireframe: true, opacity: .9 }));
  const heart = new THREE.Mesh(new THREE.OctahedronGeometry(.42), mat(THREE.MeshBasicMaterial, { opacity: .35 }));
  const rings = [2.25, 2.6].map((radius, i) => {
    const ring = new THREE.Mesh(new THREE.TorusGeometry(radius, .008, 6, 120), mat(THREE.MeshBasicMaterial, { opacity: .5 }));
    ring.rotation.x = 1.2 + i * .9;
    return ring;
  });
  core.add(outer, nodes, inner, heart, ...rings);
  scene.add(core);

  // Orbiting particle field (random points in a spherical shell)
  const count = mobile ? 600 : 1600;
  const pos = new Float32Array(count * 3);
  const v = new THREE.Vector3();
  for (let i = 0; i < count; i++) {
    v.set(Math.random() - .5, Math.random() - .5, Math.random() - .5).normalize().multiplyScalar(3 + Math.random() * 7).toArray(pos, i * 3);
  }
  const starGeo = new THREE.BufferGeometry();
  starGeo.setAttribute("position", new THREE.BufferAttribute(pos, 3));
  const stars = new THREE.Points(starGeo, mat(THREE.PointsMaterial, { size: .03, opacity: .7 }));
  scene.add(stars);

  // Input state
  const mouse = { x: 0, y: 0 };
  addEventListener("pointermove", e => {
    mouse.x = e.clientX / innerWidth * 2 - 1;
    mouse.y = e.clientY / innerHeight * 2 - 1;
  }, { passive: true });

  let homeX = 0;
  function resize() {
    renderer.setSize(innerWidth, innerHeight, false);
    camera.aspect = innerWidth / innerHeight;
    camera.updateProjectionMatrix();
    const wide = innerWidth >= 700;
    homeX = wide ? Math.min(3, 7.3 * camera.aspect * .23) : 0;
    core.scale.setScalar(wide ? 1 : .6);
  }
  addEventListener("resize", resize);
  resize();

  const clock = new THREE.Clock();
  let time = 0, tiltX = 0, tiltY = 0, scroll = 0;
  core.position.x = homeX;

  renderer.setAnimationLoop(() => {
    const dt = Math.min(clock.getDelta(), .05);
    const ease = 1 - Math.pow(.001, dt); // frame-rate independent smoothing
    time += dt * speed;

    const max = document.documentElement.scrollHeight - innerHeight;
    scroll += ((max > 0 ? scrollY / max : 0) - scroll) * ease;
    tiltX += (mouse.y * .5 - tiltX) * ease;
    tiltY += (mouse.x * .7 - tiltY) * ease;

    // Scrolling drifts the core to the centre and fades it behind content
    const past = Math.min(scrollY / innerHeight, 1);
    core.position.x += (homeX * (1 - past) - core.position.x) * ease;
    core.position.y = Math.sin(time * .9) * .15 + (innerWidth < 700 ? 1.1 : 0);
    core.rotation.set(tiltX + scroll * 3, tiltY + time * .2 + scroll * 4, 0);
    materials.forEach(m => m.opacity = m.userData.base * (m === stars.material ? 1 : 1 - past * .6));

    inner.rotation.set(-time * .5, time * .7, 0);
    heart.rotation.y = -time;
    heart.scale.setScalar(1 + Math.sin(time * 2) * .12);
    rings[0].rotation.y = time * .5;
    rings[1].rotation.y = -time * .35;
    stars.rotation.set(tiltX * .15, time * .04 + tiltY * .15, 0);
    camera.position.z = 7 + scroll * 1.5;

    renderer.render(scene, camera);
  });
}

/* Start the scene, or switch to the CSS fallback */
try {
  if (!window.THREE) throw new Error("Three.js did not load");
  initScene();
} catch (err) {
  document.documentElement.classList.add("no-webgl");
  console.warn("3D disabled:", err.message);
}
applyTheme();
</script>
</body>
</html>
