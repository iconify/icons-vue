<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x5492g-5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-plus-fill" /></template>
<style>
.x5492g-5j {
  fill: currentColor;
  d: path("M7 3h10c1.348.001 2.357 1.478 2.894 2.553L20.618 7H3.382l.724-1.447C4.643 4.478 5.652 3.001 7 3m14 6v9a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V9Zm-8 9v-2h2a1 1 0 0 0 0-2h-2v-2a1 1 0 0 0-2 0v2H9a1 1 0 0 0 0 2h2v2a1 1 0 0 0 2 0");
}

</style>
