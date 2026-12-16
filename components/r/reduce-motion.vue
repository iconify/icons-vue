<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n97gfwsou"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:reduce-motion" /></template>
<style>
.n97gfwsou {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M18 3C20.2091 3 22 4.7909 22 7C22 9.2091 20.2091 11 18 11C15.7909 11 14 9.2091 14 7C14 4.7909 15.7909 3 18 3ZM2 7L10 7M6 3L11 3M6 11L11 11M7 17C8.1046 17 9 17.8954 9 19C9 20.1046 8.1046 21 7 21C5.8954 21 5 20.1046 5 19C5 17.8954 5.8954 17 7 17ZM2 19L5 19M9 19L22 19");
}

</style>
