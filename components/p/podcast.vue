<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yvz9c8brq.css';
import '../../css/d/dwwu2gbvz.css';
import '../../css/u/u6h9loi4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="yvz9c8brq"/><path class="dwwu2gbvz"/><path class="u6h9loi4k"/><line x1="12" x2="12" y1="15.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:podcast" /></template>
