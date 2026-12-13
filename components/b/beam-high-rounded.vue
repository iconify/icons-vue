<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a2-13qb9f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-symbols:beam-high-rounded" /></template>
<style>
.a2-13qb9f {
  fill: currentColor;
  d: path("M20.588 15.938q-.413 1.912-1.138 3.437q-.425.85-1.325 1.138t-1.8-.038l-12-4.3q-.6-.2-.963-.712T3 14.3V9.7q0-.65.363-1.162t.962-.713l12-4.3q.9-.325 1.788-.025t1.337 1.125q.725 1.525 1.138 3.438T21 12t-.413 3.938");
}

</style>
