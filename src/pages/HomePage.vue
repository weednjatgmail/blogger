<script setup>
import Example from '@/components/Example.vue';
import { AppState } from '@/AppState.js';
import BlogListing from '@/components/BlogListing.vue';
import { blogsService } from '@/services/BlogsService.js';
import { logger } from '@/utils/Logger.js';
import { Pop } from '@/utils/Pop.js';
import { computed, onMounted } from 'vue';

const blogs = computed(() => AppState.blogs)
const account = computed(() => AppState.account)

onMounted(() => {
  getBlogs()
})

async function getBlogs() {

  try {
    await blogsService.getBlogs()
  }
  catch (error) {
    Pop.error(error)
    logger.error('COULD NOT GET HOUSES', error)

  }
}
</script>

<template>
  <Example />

  <h2> header </h2>

  <div v-for="blog in blogs" :key="blog.id">
    <BlogListing :blogProp="blog" />


  </div>


</template>

<style scoped lang="scss"></style>
