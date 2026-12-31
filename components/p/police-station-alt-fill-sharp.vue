<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6tb-ta2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:police-station-alt-fill-sharp" /></template>
<style>
.g6tb-ta2r {
  fill: currentColor;
  d: path("M15 22v-5a1 1 0 0 0-1-1h-4a1 1 0 0 0-1 1v5H3a1 1 0 0 1 0-2h1V3a1 1 0 0 1 1-1h14a1 1 0 0 1 1 1v17h1a1 1 0 0 1 0 2ZM8 7.125v1.5c.001 2.409 1.475 4.097 3.594 5.039a1 1 0 0 0 .812 0c2.119-.942 3.593-2.63 3.594-5.039v-1.5a1 1 0 0 0-1-1c-.884 0-1.706-.405-2.4-.925a1 1 0 0 0-1.2 0c-.694.52-1.516.925-2.4.925a1 1 0 0 0-1 1M13 22h-2v-4h2Z");
}

</style>
