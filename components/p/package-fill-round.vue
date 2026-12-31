<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gv7inny_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:package-fill-round" /></template>
<style>
.gv7inny_f {
  fill: currentColor;
  d: path("m3.382 7l.724-1.447C4.848 4.069 6.307 3 8 3h8c1.693 0 3.152 1.069 3.894 2.553L20.618 7ZM21 9v7a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 21H8a5 5 0 0 1-5-5V9Z");
}

</style>
