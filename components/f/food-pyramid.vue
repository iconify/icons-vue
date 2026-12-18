<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/alk901d-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="alk901d-d"/><line x1="8.73" x2="15.27" y1="9.5" y2="9.5"/><line x1="5.73" x2="18.27" y1="15" y2="15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:food-pyramid" /></template>
