<template>
  <div class="app">
    <h1>{{ naslov }}</h1>

    <!-- Unos novog zadatka -->
    <div class="unos">
      <input
        v-model="noviZadatak"
        placeholder="Upisite novi zadatak..."
        @keyup.enter="dodajZadatak"
      />
      <button @click="dodajZadatak">Dodaj</button>
    </div>

    <!-- Filter dugmadi -->
    <div class="filteri">
      <button
        v-for="f in filteri"
        :key="f.vrijednost"
        :class="{ aktivan: aktivniFilter === f.vrijednost }"
        @click="aktivniFilter = f.vrijednost"
      >
        {{ f.naziv }}
      </button>
    </div>

    <!-- Lista zadataka -->
    <ul v-if="filtriraneListe.length > 0">
      <li v-for="zadatak in filtriraneListe" :key="zadatak.id">
        <input type="checkbox" v-model="zadatak.zavrsen" />
        <span :class="{ zavrsen: zadatak.zavrsen }">
          {{ zadatak.tekst }}
        </span>
        <button class="obrisi" @click="obrisiZadatak(zadatak.id)">✕</button>
      </li>
    </ul>
    <p v-else class="prazno">Nema zadataka za prikaz.</p>

    <!-- Status -->
    <p class="status">{{ preostali.length }} od {{ zadaci.length }} zadataka preostalo</p>

    <!-- Ocisti zavrsene -->
    <button v-if="zavrseni.length > 0" class="ocisti" @click="ocistiZavrsene">
      Obriši završene ({{ zavrseni.length }})
    </button>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// ── Podaci ──────────────────────────────────────────────────
const naslov = ref('Moja To-Do Lista')

const zadaci = ref([
  { id: 1, tekst: 'Nauciti Vue.js', zavrsen: false },
  { id: 2, tekst: 'Izgraditi aplikaciju', zavrsen: false },
  { id: 3, tekst: 'Pokazati prijatelju', zavrsen: false },
])

const noviZadatak = ref('')
const sljedeciId = ref(4)

// ── Filter ───────────────────────────────────────────────────
const aktivniFilter = ref('svi')

const filteri = [
  { naziv: 'Svi', vrijednost: 'svi' },
  { naziv: 'Preostali', vrijednost: 'preostali' },
  { naziv: 'Završeni', vrijednost: 'zavrseni' },
]

// ── Computed ─────────────────────────────────────────────────
const preostali = computed(() => zadaci.value.filter((z) => !z.zavrsen))
const zavrseni = computed(() => zadaci.value.filter((z) => z.zavrsen))

const filtriraneListe = computed(() => {
  if (aktivniFilter.value === 'preostali') return preostali.value
  if (aktivniFilter.value === 'zavrseni') return zavrseni.value
  return zadaci.value
})

// ── Metode ───────────────────────────────────────────────────
function dodajZadatak() {
  const tekst = noviZadatak.value.trim()
  if (!tekst) return
  zadaci.value.push({ id: sljedeciId.value++, tekst, zavrsen: false })
  noviZadatak.value = ''
}

function obrisiZadatak(id) {
  zadaci.value = zadaci.value.filter((z) => z.id !== id)
}

function ocistiZavrsene() {
  zadaci.value = zadaci.value.filter((z) => !z.zavrsen)
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #f0f2f5;
  font-family: Arial, sans-serif;
}

.app {
  max-width: 560px;
  margin: 60px auto;
  background: #fff;
  border-radius: 12px;
  padding: 32px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

h1 {
  font-size: 1.6rem;
  color: #333;
  margin-bottom: 24px;
  text-align: center;
}

/* --- Unos --- */
.unos {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.unos input {
  flex: 1;
  padding: 10px 14px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s;
}

.unos input:focus {
  border-color: #42b883;
}

.unos button {
  padding: 10px 18px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
  transition: background 0.2s;
}

.unos button:hover {
  background: #369870;
}

/* --- Filteri --- */
.filteri {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.filteri button {
  flex: 1;
  padding: 7px;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: #fff;
  cursor: pointer;
  font-size: 0.85rem;
  color: #666;
  transition: all 0.2s;
}

.filteri button.aktivan {
  background: #42b883;
  color: white;
  border-color: #42b883;
}

/* --- Lista --- */
ul {
  list-style: none;
  margin-bottom: 16px;
}

li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 8px;
  border-bottom: 1px solid #f0f0f0;
}

li span {
  flex: 1;
  font-size: 0.95rem;
  color: #333;
  transition: color 0.2s;
}

li span.zavrsen {
  text-decoration: line-through;
  color: #aaa;
}

li input[type='checkbox'] {
  width: 17px;
  height: 17px;
  accent-color: #42b883;
  cursor: pointer;
}

button.obrisi {
  background: none;
  border: none;
  color: #ccc;
  cursor: pointer;
  font-size: 1rem;
  padding: 2px 6px;
  border-radius: 4px;
  transition: color 0.2s;
}

button.obrisi:hover {
  color: #e05c5c;
}

/* --- Footer --- */
.status {
  font-size: 0.85rem;
  color: #999;
  text-align: center;
  margin-top: 12px;
}

.prazno {
  text-align: center;
  color: #bbb;
  padding: 24px 0;
  font-size: 0.9rem;
}

button.ocisti {
  display: block;
  margin: 14px auto 0;
  padding: 8px 16px;
  background: none;
  border: 1px solid #e05c5c;
  color: #e05c5c;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
  transition: all 0.2s;
}

button.ocisti:hover {
  background: #e05c5c;
  color: white;
}
</style>




