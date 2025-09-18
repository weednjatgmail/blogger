<script setup>
import { AppState } from '@/AppState.js';
import { Blog } from '@/models/Blog.js';
import { blogsService } from '@/services/BlogsService.js';
import { logger } from '@/utils/Logger.js';
import { Pop } from '@/utils/Pop.js';
import { computed } from 'vue';

const account = computed(() => AppState.account)

const props = defineProps({
    blogProp: { type: Blog, required: true },
})

function setActiveBlog() {

    blogsService.setActiveBlog(props.blogProp)

}

</script>


<template>


    <h2 @click="setActiveBlog()"> {{ blogProp.title }}</h2>




    <p> {{ blogProp.creator.name }}</p>

</template>


<style lang="scss" scoped></style>