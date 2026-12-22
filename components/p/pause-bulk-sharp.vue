<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mne9o2e7u"/><path class="uia8w56mb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:pause-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.mne9o2e7u {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 2h5a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1m11 0h5a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1h-5a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1");
}

.uia8w56mb {
  d: path("M3 21V3a1 1 0 0 1 1-1h5a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1m11 0V3a1 1 0 0 1 1-1h5a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1h-5a1 1 0 0 1-1-1M5 4v16h3V4Zm11 0v16h3V4Z");
}

</style>
