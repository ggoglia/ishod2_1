<template>
  <q-page class="flex flex-center">
    <q-btn color="secondary" to="/" label="Go to Index Page" no-caps />
    <div>
    <div class="q-pa-md">
    <div class="q-gutter-md" style="max-width: 300px">
    <q-input
      standout="bg-teal text-white"
      v-model=ime
      label="Ime"
    />
  </div>
  <div class="q-gutter-md" style="max-width: 300px">
    <q-input
      standout="bg-teal text-white"
      v-model=prezime
      label="Prezime"
    />
  </div>
</div>
    <q-btn
        class="q-mt-md"
        color="primary"
        label="Spremi"
        @click="spremi()"
        no-caps
      />
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')

function spremi() {
  console.log(ime.value, prezime.value)
}

</script>
