<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":48,"height":48};
const content = `<path class="ac_a16bgm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="arcticons:pixelfed-alt" /></template>
<style>
.ac_a16bgm {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M26.219 5.715H11.86a3.167 3.167 0 0 0-3.167 3.167v32.404a1 1 0 0 0 1.742.67l9.274-10.25a2 2 0 0 1 1.483-.657h5.446c6.996 0 12.667-5.671 12.667-12.667q0-.119-.003-.238c-.277-7.002-6.077-12.511-13.084-12.429");
}

</style>
