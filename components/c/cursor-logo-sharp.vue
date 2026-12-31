<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pd4s_ywra"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cursor-logo-sharp" /></template>
<style>
.pd4s_ywra {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 3l7.794 4.5v9L12 21l-7.794-4.5v-9ZM4.206 7.5h15.588L12 21m0 0v-9L4.206 7.5");
}

</style>
