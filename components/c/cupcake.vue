<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fj7--obdx.css';
import '../../css/a/a1xe22byc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fj7--obdx"/><line x1="9.75" x2="10.25" y1="13" y2="21"/><line x1="14.25" x2="13.75" y1="13" y2="21"/><path class="a1xe22byc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cupcake" /></template>
