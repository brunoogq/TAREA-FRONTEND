<template>
  <q-page class="dragon-ball-bg q-pa-md flex flex-center">
    
    <div class="main-container shadow-24 q-pa-xl">

      <div class="text-center q-mb-lg">
        <div class="text-h4 text-weight-bold text-orange-5 letter-spacing-4">Buscador de Dragon Ball</div>
      </div>

      <div class="search-wrapper q-mb-xl">
        <SearchBar @search="filterCharacters" />
      </div>

      <q-separator dark class="q-mb-xl" color="orange-8" style="opacity: 0.4;" />

      <div class="list-wrapper">
        <CharacterList :characters="filteredCharacters" :loading="loading" />
      </div>

    </div>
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

<style scoped>
.dragon-ball-bg {
  background: radial-gradient(circle, #1a1a2e 0%, #0f0c1b 100%);
  min-height: 100vh;
}

.main-container {
  background: rgba(20, 20, 35, 0.75);
  backdrop-filter: blur(10px);
  border: 2px solid #ff9800;
  border-radius: 20px;
  width: 100%;
  max-width: 1200px;
  box-shadow: 0 0 30px rgba(255, 152, 0, 0.15);
}


.search-wrapper {
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 30px;
  padding: 4px;
}

.letter-spacing-2 {
  letter-spacing: 3px;
  font-weight: 700;
}

@media (max-width: 600px) {
  .main-container {
    padding: 20px !important;
    border-radius: 10px;
    border-left: none;
    border-right: none;
  }
  .responsive-logo {
    width: 240px;
  }
}
</style>