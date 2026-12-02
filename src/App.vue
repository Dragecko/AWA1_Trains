<script setup>
import { onMounted, ref } from 'vue';
import { gsap } from 'gsap';
import LogoCff from './components/LogoCff.vue';
import HomeHero from './components/HomeHero.vue';

const items = ref([]);
const loading = ref(true);
const error = ref('');
const current = ref(null);
const train = ref(null);
const title = ref(null);

// Empty timeline kept in a variable (built once, then restarted)
let tl = null;

onMounted(async () => {
  try {
    const response = await fetch('/api/items');
    if (!response.ok) throw new Error('API indisponible');
    items.value = await response.json();
  } catch (e) {
    error.value = e.message;
  } finally {
    loading.value = false;
  }
});

// --- red courtain annimation ---
const curtain = ref(false);
const HALF = 650;

function changeView(next) {
  if (curtain.value) return;

  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    next();
    return;
  }

  curtain.value = true;
  setTimeout(next, HALF);
  setTimeout(() => { curtain.value = false; }, HALF * 2);
}

function killTimeline() {
  if (tl) {
    tl.kill();
    tl = null;
  }
  if (train.value) gsap.set(train.value, { clearProps: 'all' });
  if (title.value) gsap.set(title.value, { clearProps: 'all' });
}

// Opens a train's detail view
function open(item) {
  changeView(() => {
    killTimeline();
    current.value = item;
    window.scrollTo(0, 0);
  });
}

// Builds the timeline once, then restarts it on every click
function play() {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  if (!train.value || !title.value) return;

  if (!tl) {
    tl = gsap.timeline({ paused: true });

    // Step 1 — train exits left (and title fades out with it)
    // duration 0.55: short exit so the sequence stays snappy, still readable as motion
    tl.to(train.value, {
      xPercent: -110,
      opacity: 0,
      duration: 0.55,
      ease: 'power2.in',
    });
    tl.to(title.value, {
      opacity: 0,
      y: -12,
      duration: 0.35,
      ease: 'power1.in',
    }, 0);

    // Step 2 — train returns from the background (S4 tween reused)
    // '-=.2' starts this tween 0.2s before the previous one ends → overlap, less dead air
    tl.fromTo(
      train.value,
      { xPercent: 40, y: -90, scale: 0.35, opacity: 0 },
      { xPercent: 0, y: 0, scale: 1, opacity: 1, duration: 1.4, ease: 'power2.out' },
      '-=.2',
    );

    // Step 3 — name reappears (position parameter)
    // '-=0.35': title fades in near the end of the arrival so both feel linked
    tl.fromTo(
      title.value,
      { opacity: 0, y: 16 },
      { opacity: 1, y: 0, duration: 0.45, ease: 'power2.out' },
      '-=0.35',
    );
  }

  tl.restart();
}

// Goes back to the list
function back() {
  changeView(() => {
    killTimeline();
    current.value = null;
  });
}
</script>

<template>
  <header class="site-header">
    <div class="brand">
      <LogoCff :width="108" />
      <strong class="brand-name">CFF</strong>
      <span class="brand-sub">LA COLLECTION<br>FERROVIAIRE</span>
    </div>
    <div class="nav-end">
      <span>FR</span>
      <span>SUISSE - 46° N</span>
    </div>
  </header>

  <main>
    <!-- LIST VIEW -->
    <template v-if="!current">
      <!-- Landing page (component) -->
      <HomeHero />

      <!-- The collection -->
      <section id="flotte" class="collection">
        <div class="collection-intro">
          <h2>Trois signatures.<br><span>Une collection.</span></h2>
          <p>Découvrez le caractère et la conception de chaque modèle.</p>
        </div>

        <p v-if="loading">Chargement…</p>
        <p v-if="error" role="alert">{{ error }}</p>

        <!-- clic open the detail page for da train -->
        <section
          v-for="item in items"
          :key="item.id"
          class="card"
          tabindex="0"
          @click="open(item)"
          @keydown.enter="open(item)"
        >
          <div class="card-info">
            <small>{{ item.code }}</small>
            <h2>{{ item.name }}</h2>
            <p>{{ item.description }}</p>
          </div>
          <img class="card-image" :src="item.image" :alt="'Visualisation du ' + item.name">
          <strong class="card-number">0{{ item.id }}</strong>
        </section>
      </section>
    </template>

    <!-- detailled vue -->
    <section v-else class="detail">
      <button type="button" class="back" @click="back">← La collection</button>
      <small>{{ current.code }}</small>
      <h1 ref="title">{{ current.name }}</h1>
      <img ref="train" class="detail-image" :src="current.image" :alt="'Visualisation du ' + current.name">
      <button type="button" class="play" @click="play">▶ Faire rouler</button>
      <p>{{ current.description }}</p>
    </section>
  </main>

  <div class="curtain" :class="{ run: curtain }" aria-hidden="true">CFF / LA COLLECTION</div>
</template>
