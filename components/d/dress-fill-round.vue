<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y7p_uxbtc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:dress-fill-round" /></template>
<style>
.y7p_uxbtc {
  fill: currentColor;
  d: path("M15.997 2H16a1 1 0 0 1 .981.804l.865 4.327c.131.654.04 1.333-.258 1.93L16.618 11H7.382l-.97-1.939a3 3 0 0 1-.258-1.93l.865-4.327A1 1 0 0 1 9 3c0 .796.316 1.559.879 2.121A3 3 0 0 0 15 3a1 1 0 0 1 .997-1m2.935 15.018A3.352 3.352 0 0 1 16 22H8a3.353 3.353 0 0 1-2.932-4.982L7.3 13h9.4Z");
}

</style>
