<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="suetofbsa"/><path class="kun77o0rw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mobile-chat-corner-top-right-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.kun77o0rw {
  d: path("m16.414 9l-2.707 2.707A1 1 0 0 1 12 11V3a1 1 0 0 1 1-1h8a1 1 0 0 1 1 1v5a1 1 0 0 1-1 1Z");
}

.suetofbsa {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 22a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1v8a3 3 0 0 0 3 3a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1Z");
}

</style>
