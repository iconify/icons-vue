<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ctr0u1usn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:door-open-fill-sharp" /></template>
<style>
.ctr0u1usn {
  fill: currentColor;
  d: path("M13.757 2.03A.998.998 0 0 1 15 3v1h3a1 1 0 0 1 1 1v15h2a1 1 0 0 1 0 2h-3a1 1 0 0 1-1-1V6h-2v15a1 1 0 0 1-1 1H3a1 1 0 0 1 0-2h2V5a1 1 0 0 1 .757-.97ZM10 11a1 1 0 0 0 0 2h.01a1 1 0 0 0 0-2Z");
}

</style>
