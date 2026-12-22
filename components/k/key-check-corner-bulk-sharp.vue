<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y9kbw7bwk"/><path class="exxw2fnky"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:key-check-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.exxw2fnky {
  d: path("m12.293 3.293l1-1a.999.999 0 1 1 1.414 1.414L14.414 4l1.293 1.293a1 1 0 0 1-.845 1.697a1.001 1.001 0 0 1-1.698.846l-1.292-1.293l-3.165 3.164a.999.999 0 1 1-1.414-1.414ZM17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

.y9kbw7bwk {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M8.707 8.293a3.83 3.83 0 1 1-5.416 5.416a3.83 3.83 0 0 1 5.416-5.416");
}

</style>
