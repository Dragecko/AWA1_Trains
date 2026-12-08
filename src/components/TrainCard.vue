<script setup>
import { onMounted, onUnmounted, ref } from 'vue';

defineProps({ item: Object });
defineEmits(['open']);

const card = ref(null);
const visible = ref(false);
let observer = null;

onMounted(() => {
  // The observer tells us when the card enters the screen
  observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting) {
      visible.value = true;
      observer.disconnect(); // revealed once, no need to keep watching
    }
  }, { threshold: 0.2 }); // 20 % of the card must be on screen

  observer.observe(card.value);
});

// Cleanup: stop observing when the card leaves the page (detail view)
onUnmounted(() => observer.disconnect());
</script>

<template>
  <section
    ref="card"
    class="card reveal"
    :class="{ visible }"
    tabindex="0"
    @click="$emit('open')"
    @keydown.enter="$emit('open')"
  >
    <div class="card-info">
      <small>{{ item.code }}</small>
      <h2>{{ item.name }}</h2>
      <p>{{ item.description }}</p>
    </div>
    <img class="card-image" :src="item.image" :alt="'Visualisation du ' + item.name">
    <strong class="card-number">0{{ item.id }}</strong>
  </section>
</template>
