<template>
  <q-page style="background: #1a1a2e">
    <!-- LOGO -->
    <div class="flex flex-center q-pt-lg">
      <img
        src="https://dragonball-api.com/logo.webp"
        alt="Dragon Ball"
        style="max-width: 300px"
      />
    </div>

    <!-- BARRA DE BÚSQUEDA -->
    <SearchBar @search="filterCharacters" />

    <!-- LISTA DE PERSONAJES -->
    <CharacterList :characters="filteredCharacters" :loading="loading" />
  </q-page>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import SearchBar from '../components/SearchBar.vue'
import CharacterList from '../components/CharacterList.vue'

const characters = ref([])
const filteredCharacters = ref([])
const loading = ref(true)

onMounted(async () => {
  try {
    const { data } = await axios.get('https://dragonball-api.com/api/characters?limit=50')
    characters.value = data.items
    filteredCharacters.value = data.items
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }
})

function filterCharacters(query) {
  filteredCharacters.value = characters.value.filter(c =>
    c.name.toLowerCase().includes(query.toLowerCase())
  )
}
</script>