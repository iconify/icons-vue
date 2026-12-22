<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tra8485gr"/><path class="j1blupu5k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:walking-bulk-round" /></template>
<style>
.cuyn6tgcc {
  fill: currentColor;
}

.j1blupu5k {
  d: path("M11.445 9.168a1 1 0 0 1 1.387.277l1.853 2.779l1.762.882a1 1 0 1 1-.894 1.788l-2-1a1 1 0 0 1-.385-.339l-.661-.992l-.459 2.297l2.846 5.693a1 1 0 1 1-1.788.894L11 17.236l-2.106 4.211a1 1 0 1 1-1.788-.894l2.94-5.88l.5-2.502l-.706.471l-.891 2.674a1.001 1.001 0 0 1-1.898-.632l1-3c.071-.211.209-.393.394-.516Z");
}

.tra8485gr {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11.158 4.221a2 2 0 1 1 3.684 1.558a2 2 0 0 1-3.684-1.558");
}

</style>
