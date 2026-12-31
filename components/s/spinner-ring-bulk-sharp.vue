<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kh9c9mbhj"/><path class="gdkr_7b7y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:spinner-ring-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.gdkr_7b7y {
  d: path("M15.827 2.761a9.9 9.9 0 0 1 3.244 2.168a9.9 9.9 0 0 1 2.168 3.244A9.9 9.9 0 0 1 22 12a1 1 0 0 1-2 0a7.9 7.9 0 0 0-.609-3.061a7.9 7.9 0 0 0-1.734-2.596a7.9 7.9 0 0 0-2.596-1.734A7.9 7.9 0 0 0 12 4a1 1 0 0 1 0-2a9.9 9.9 0 0 1 3.827.761");
}

.kh9c9mbhj {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18.613 19.501a9.999 9.999 0 0 1-16.608-7.189A10 10 0 0 1 7.46 3.09a1 1 0 1 1 .908 1.782a8 8 0 1 0 10.76 10.76a1 1 0 0 1 1.782.908a9.9 9.9 0 0 1-2.297 2.961");
}

</style>
