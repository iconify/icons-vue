<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ebx7htpxk"/><path class="zz1w-wbhi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:high-heel-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.ebx7htpxk {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18 21h-4a1 1 0 0 1-.707-.293c-.524-.524-1.011-1.088-1.496-1.648a39 39 0 0 0-1.662-1.83a13.5 13.5 0 0 0-1.902-1.623a9 9 0 0 0-2.302-1.156A9.3 9.3 0 0 0 3 14a1 1 0 0 1-1-1V4a1 1 0 0 1 1.857-.514c1.358 2.261 3.017 4.357 5.038 6.062a17.75 17.75 0 0 0 6.378 3.49c.556.147 1.117.276 1.678.404c.566.128 1.134.256 1.693.411c1.008.28 2.128.669 2.8 1.518A2.6 2.6 0 0 1 22 17a4 4 0 0 1-4 4");
}

.zz1w-wbhi {
  d: path("M4 20a1 1 0 0 1-2 0v-7a1 1 0 0 1 2 0Z");
}

</style>
