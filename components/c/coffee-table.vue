<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h4un34nro.css';
import '../../css/g/g5z8frqlh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="h4un34nro"/><line x1="5.5" x2="5.5" y1="13" y2="20"/><line x1="18.5" x2="18.5" y1="13" y2="20"/><line x1="5.5" x2="18.5" y1="16.5" y2="16.5"/><path class="g5z8frqlh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coffee-table" /></template>
