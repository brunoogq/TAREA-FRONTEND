<template>
  <q-card class="character-card">
    <q-img :src="character.image" :alt="character.name" height="200px" />
    <q-card-section>
      <div class="text-h6">{{ character.name }}</div>
      <div class="text-subtitle2">{{ character.race }}</div>
      <q-badge :color="character.affiliation === 'Z Fighter' ? 'blue' : 'red'">
        {{ character.affiliation }}
      </q-badge>
    </q-card-section>
    <q-card-section>
      <div>⚡ Ki base: {{ character.ki }}</div>
      <div>💥 Ki máximo: {{ character.maxKi }}</div>
    </q-card-section>
  </q-card>
</template>

<script setup>
defineProps(['character'])
</script>

<style scoped>
.character-card {
  transition: transform 0.2s;
  cursor: pointer;
}
.character-card:hover {
  transform: scale(1.03);
}
</style>