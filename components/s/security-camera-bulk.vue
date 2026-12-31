<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b3az41lbw"/><path class="glni5ac-e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:security-camera-bulk" /></template>
<style>
.b3az41lbw {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2.789 9.398A3 3 0 0 1 4.91 5.723l11.591-3.106a3 3 0 0 1 3.675 2.122l1.035 3.863a3 3 0 0 1-2.121 3.675L7.499 15.383a3 3 0 0 1-3.675-2.122Z");
}

.cuyn6tgcc {
  fill: currentColor;
}

.glni5ac-e {
  d: path("m16.571 6.74l.518 1.932a1 1 0 0 1-1.932.518l-.518-1.932a1 1 0 0 1 1.932-.518M13 13.141V15a.997.997 0 0 0 1 1h4a1 1 0 0 1 2 0v5a1 1 0 0 1-2 0v-3h-4a3 3 0 0 1-3-3v-1.859a1 1 0 0 1 2 0");
}

</style>
