<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4qcau28p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:hanger-fill-sharp" /></template>
<style>
.m4qcau28p {
  fill: currentColor;
  d: path("m13.049 11.594l8.615 7.659A.998.998 0 0 1 21 21H3a.998.998 0 0 1-.664-1.747l8.693-7.728c.07-.576.287-1.124.628-1.594c.334-.463.767-.836 1.203-1.199C13.433 8.254 14 7.827 14 7a1.998 1.998 0 0 0-2.766-1.847A2 2 0 0 0 10 7a1 1 0 0 1-2 0a4 4 0 0 1 8 0c0 .744-.222 1.464-.657 2.069c-.334.463-.767.836-1.203 1.199s-.944.749-1.091 1.326");
}

</style>
