<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-hafmblj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:megaphone-fill-sharp" /></template>
<style>
.o-hafmblj {
  fill: currentColor;
  d: path("M12 15.618V6.382l8.553-4.276A1 1 0 0 1 22 3v16a1 1 0 0 1-1.447.894ZM10 7v6H3a1 1 0 0 1-1-1V8a1 1 0 0 1 1-1Zm0 8v6a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1v-6Z");
}

</style>
