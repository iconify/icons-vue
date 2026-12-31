<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ut282-bnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:projector-fill-sharp" /></template>
<style>
.ut282-bnk {
  fill: currentColor;
  d: path("M18.901 7H21a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1h-2.382l.276.553a1 1 0 1 1-1.788.894L16.382 19H7.618l-.724 1.447a1 1 0 1 1-1.788-.894L5.382 19H3a1 1 0 0 1-1-1V8a1 1 0 0 1 1-1h6.099a5.003 5.003 0 0 1 9.802 0M11 8a3 3 0 1 0 6 0a3 3 0 0 0-6 0m3-1a1 1 0 1 1 0 2a1 1 0 0 1 0-2m-6 7v-2a1 1 0 0 0-2 0v2a1 1 0 0 0 2 0");
}

</style>
