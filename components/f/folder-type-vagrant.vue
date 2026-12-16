<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":32,"height":32};
const content = `<path class="t2--z9bhm"/><path class="fzlkvhb5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vscode-icons:folder-type-vagrant" /></template>
<style>
.fzlkvhb5s {
  fill: var(--svg-color--1868f2, #1868f2);
  d: path("M10 11.6h6.66v4.86L23.34 30h-6.68L10 16.46zm13.34 4.86V11.6H30v4.86l-6.1 12.39l-3.34-6.78z");
}

.t2--z9bhm {
  fill: var(--svg-color--244176, #244176);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21zm0 4.2h-8.2l1.1-2.1h7.1z");
}

</style>
