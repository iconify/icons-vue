<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldapjfk9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:repeat-2-sharp-fill" /></template>
<style>
.ldapjfk9m {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2.7071 6.2929L6 3L9.2929 6.2929M6 3L6 18L12 18M21.2929 17.7071L18 21L14.7071 17.7071M18 21L18 6L12 6");
}

</style>
