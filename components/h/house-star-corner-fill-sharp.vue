<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w3wr1tr6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:house-star-corner-fill-sharp" /></template>
<style>
.w3wr1tr6r {
  fill: currentColor;
  d: path("M20.334 8.963c.415.364.457.996.094 1.412l-.658.752q-.137.154-.323.244l-1.984.945a1 1 0 0 1-.188.067c-.411.102-.796.29-1.129.552c-.334.26-.608.589-.804.963a1 1 0 0 1-.756.526l-.023.003a3.005 3.005 0 0 0-1.688 5.098l.049.049c.213.213.319.511.288.811q-.028.27-.009.54A1 1 0 0 1 12.206 22H4a1 1 0 0 1-1-1V10c0-.288.124-.563.341-.753l8-7a1 1 0 0 1 1.318 0Zm-1.44 5.89l.666 1.331l1.581.226a1.001 1.001 0 0 1 .566 1.697l-1.136 1.136l.215 1.293a1 1 0 0 1-.392.968a1 1 0 0 1-1.041.09L18 20.918l-1.353.676a1 1 0 0 1-1.041-.09a1 1 0 0 1-.392-.968l.215-1.293l-1.136-1.136a1.001 1.001 0 0 1 .566-1.697l1.581-.226l.666-1.331a.998.998 0 0 1 1.788 0");
}

</style>
