<template>
  <div class="q-pa-md">
    <q-input
      v-model="search"
      outlined
      placeholder="Buscar personaje..."
      bg-color="white"
      @update:model-value="$emit('search', search)"
    >
      <template v-slot:append>
        <q-icon name="search" />
      </template>
    </q-input>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const search = ref('')
defineEmits(['search'])
</script>