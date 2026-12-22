<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbb6kw7le"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:eye-closed-fill-sharp" /></template>
<style>
.pbb6kw7le {
  fill: currentColor;
  d: path("m19.298 12.144l1.534 2.301a1 1 0 0 1-1.664 1.11l-1.462-2.194c-.776.486-1.61.871-2.483 1.145l.726 2.178a1.001 1.001 0 0 1-1.898.632l-.796-2.389c-.834.097-1.676.097-2.51 0l-.796 2.389a1.001 1.001 0 0 1-1.898-.632l.726-2.178a10.7 10.7 0 0 1-2.483-1.145l-1.462 2.194a1 1 0 0 1-1.664-1.11l1.534-2.301a10.8 10.8 0 0 1-2.625-3.759a1 1 0 0 1 1.846-.77a8.75 8.75 0 0 0 16.154 0a1.003 1.003 0 0 1 1.308-.538a1 1 0 0 1 .538 1.308a10.8 10.8 0 0 1-2.625 3.759");
}

</style>
