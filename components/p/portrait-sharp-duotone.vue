<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="elrzwviju"/><path class="xj7_k6bkw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="keyline-icons:portrait-sharp-duotone" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.elrzwviju {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 2C4 1.4477 4.4477 1 5 1L19 1C19.5523 1 20 1.4477 20 2L20 22C20 22.5523 19.5523 23 19 23L5 23C4.4477 23 4 22.5523 4 22L4 2Z");
}

.xj7_k6bkw {
  d: path("M12 7C13.6569 7 15 8.3431 15 10C15 11.6569 13.6569 13 12 13C10.3431 13 9 11.6569 9 10C9 8.3431 10.3431 7 12 7ZM7 21L7 20C7 17.2386 9.2386 15 12 15C14.7614 15 17 17.2386 17 20L17 21L7 21Z");
}

</style>
