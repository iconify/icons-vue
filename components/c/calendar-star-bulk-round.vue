<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rovwibb1o"/><path class="d04v5gb9z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:calendar-star-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.d04v5gb9z {
  d: path("M7 3a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0Zm8 0a1 1 0 0 1 2 0v2a1 1 0 0 1-2 0Zm5 5a1 1 0 0 1 0 2H4a1 1 0 0 1 0-2Zm-7.106 4.553l.766 1.531l1.815.259a1.001 1.001 0 0 1 .565 1.697l-1.302 1.303l.248 1.493a1 1 0 0 1-.392.968a1 1 0 0 1-1.041.09L12 19.118l-1.553.776a1 1 0 0 1-1.041-.09a1 1 0 0 1-.392-.968l.248-1.493L7.96 16.04a.999.999 0 0 1 .565-1.697l1.815-.259l.766-1.531a.998.998 0 0 1 1.788 0");
}

.rovwibb1o {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 9a5 5 0 0 1 5-5h8a5 5 0 0 1 5 5v8a5 5 0 0 1-1.464 3.536A5 5 0 0 1 16 22H8a5 5 0 0 1-5-5Z");
}

</style>
