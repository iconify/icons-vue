<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fqrhe7ble"/><path class="leqthpl0i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:chat-zap-corner-bulk-sharp" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.fqrhe7ble {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m16.875 12.875l-3 3a2.94 2.94 0 0 0-.784 1.374a1 1 0 0 1-.969.751H7.414l-3.707 3.707A1 1 0 0 1 2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v8.53a1 1 0 0 1-1.499.866a3 3 0 0 0-3.626.479");
}

.leqthpl0i {
  d: path("M18.414 17H20a1.002 1.002 0 0 1 .707 1.707l-3 3a.999.999 0 1 1-1.414-1.414L17.586 19H16a1.002 1.002 0 0 1-.707-1.707l3-3a.999.999 0 1 1 1.414 1.414Z");
}

</style>
