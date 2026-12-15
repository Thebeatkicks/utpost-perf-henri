<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useQuery } from '@urql/vue'
import { graphql } from '../gql'
import NoticeList from '../components/NoticeList.vue'
import { formatDifficulty } from '../lib/format'

// Detaljvyn: frågan tar en variabel ($slug) i stället för att klistra in adressen i strängen.
// Codegen genererar typen för variablerna också – skicka fel typ, och typecheck säger ifrån.
const GuideDocument = graphql(/* GraphQL */ `
  query Guide($slug: String!) {
    guide(slug: $slug) {
      slug
      title
      region
      difficulty
      lengthKm
      heroImage
      bodyHtml
      notices {
        id
        title
        level
        status
        body {
          runs {
            text
            bold
            italic
            href
          }
        }
      }
    }
  }
`)

const route = useRoute()
// Variablerna är reaktiva: byter adressen slug kör urql frågan igen (eller svarar ur cachen).
const variables = computed(() => ({ slug: route.params.slug as string }))
const { data, fetching, error } = useQuery({ query: GuideDocument, variables })
</script>

<template>
  <p v-if="error" role="alert">{{ error.message }}</p>
  <p v-else-if="fetching || !data">Laddar…</p>
  <p v-else-if="!data.guide" role="alert">Det finns ingen guide som heter så.</p>
  <article v-else>
    <img
      v-if="data.guide.heroImage"
      class="hero-img"
      :src="`/bilder/${data.guide.heroImage}`"
      width="1200"
      height="800"
      alt=""
    />
    <h1>{{ data.guide.title }}</h1>
    <p class="muted">
      {{ data.guide.region }} · {{ formatDifficulty(data.guide.difficulty) }} ·
      {{ data.guide.lengthKm }} km
    </p>
    <!-- M9: notiserna för den här guiden kommer ur CMS:et, som data. Jämför med raden under. -->
    <NoticeList :notices="data.guide.notices" />
    <!-- Redaktionens HTML ur databasen (skuld 10). Rå HTML från servern – flyttar till CMS i M9. -->
    <!-- eslint-disable-next-line vue/no-v-html -->
    <div class="body" v-html="data.guide.bodyHtml"></div>
  </article>
</template>

<style scoped>
.muted {
  color: #777;
  font-size: 14px;
}
.body {
  max-width: 70ch;
}
.hero-img {
  width: 100%;
  height: auto;
  border-radius: 6px;
  margin-bottom: 12px;
}
</style>
