<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="prltowu-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:bank" /></template>
<style>
.prltowu-g {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 7H4c-.23 0-.296-.313-.086-.406l7.274-3.233a2 2 0 0 1 1.624 0l7.274 3.233c.21.093.143.406-.086.406zM3 21h18M6 11v6m4-6v6m4-6v6m4-6v6");
}

</style>
