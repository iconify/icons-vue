<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="of8eu7dpo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:vector-triangle-cursor-sharp" /></template>
<style>
.of8eu7dpo {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 2L7 2L7 7L2 7L2 2ZM17 2L22 2L22 7L17 7L17 2ZM2 17L7 17L7 22L2 22L2 17ZM7 4.5L17 4.5M4.5 7L4.5 17M16.6057 22L13.8292 13.8225L22 16.7352L18.5448 18.4084L16.6057 22Z");
}

</style>
