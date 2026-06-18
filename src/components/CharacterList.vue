<template>
  <div class="q-pa-md">
    <div v-if="loading" class="flex flex-center q-pa-xl">
      <q-spinner-gears color="orange" size="80px" />
    </div>
    <div v-else class="row q-gutter-md justify-center">
      <div
        v-for="character in characters"
        :key="character.id"
        class="col-12 col-sm-5 col-md-3"
      >
        <CharacterCard :character="character" />
      </div>
    </div>
  </div>
</template>

<script setup>
import CharacterCard from '../components/CharacterCard.vue'
defineProps(['characters', 'loading'])
</script>