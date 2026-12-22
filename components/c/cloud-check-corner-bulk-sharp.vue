<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="klj5mqiik"/><path class="ick6313bi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:cloud-check-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ick6313bi {
  d: path("m17 18.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a1 1 0 0 1 1.414-1.414Z");
}

.klj5mqiik {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 20a6 6 0 0 1-.74-11.955C6.794 6.596 7.715 5.283 9 4.408a6.17 6.17 0 0 1 4.398-1.022c2.541.382 4.394 2.241 5.164 4.639c.307.96.438 1.969.438 2.975a1 1 0 0 1-.419.814l-4.786 3.415a1 1 0 0 1-.135.081a3.006 3.006 0 0 0-1.57 3.44a.997.997 0 0 1-.968 1.25Z");
}

</style>
