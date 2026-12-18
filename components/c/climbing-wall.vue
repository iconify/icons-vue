<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pg5nzgxkb.css';
import '../../css/i/i1s4-zreh.css';
import '../../css/m/m4_lpntjr.css';
import '../../css/k/ke29kbczg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="pg5nzgxkb"/><path class="i1s4-zreh"/><circle class="m4_lpntjr"/><path class="ke29kbczg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:climbing-wall" /></template>
