<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="x5_1meock"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:file-type-io" /></template>
<style>
.x5_1meock {
  fill: var(--svg-color--c2c2c2, #c2c2c2);
  d: path("M2.13 2.86h5.01v4.57H2.13Zm.05 6.75H7.1v18.7H2.18Zm11.09 16.55a9.7 9.7 0 0 1-2.59-7.1a10 10 0 0 1 2.59-7.26a9.2 9.2 0 0 1 6.97-2.69a9.2 9.2 0 0 1 7 2.7a10 10 0 0 1 2.57 7.25a9.7 9.7 0 0 1-2.57 7.1a9.4 9.4 0 0 1-7 2.63a9.3 9.3 0 0 1-6.97-2.63m10.32-2.94a6.6 6.6 0 0 0 1.15-4.21a7 7 0 0 0-1.15-4.3a4 4 0 0 0-3.35-1.48a4 4 0 0 0-3.34 1.47a7 7 0 0 0-1.15 4.31a6.7 6.7 0 0 0 1.15 4.21a4 4 0 0 0 3.34 1.44a4 4 0 0 0 3.35-1.44");
}

</style>
