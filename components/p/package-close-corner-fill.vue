<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d8hvj6blt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-close-corner-fill" /></template>
<style>
.d8hvj6blt {
  fill: currentColor;
  d: path("M20.618 7H3.382l.724-1.447C4.649 4.469 5.658 3.001 7 3h10c1.341.001 2.351 1.468 2.894 2.552ZM3 9h18v3a1 1 0 0 1-1 1h-3.991A2.985 2.985 0 0 0 13 16.009V20a1 1 0 0 1-1 1H6a3 3 0 0 1-3-3Zm13.707 6.293L18 16.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 18l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 19.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 18l-1.293-1.293a.999.999 0 1 1 1.414-1.414");
}

</style>
