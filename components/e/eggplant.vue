<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/x1ob6mbwy.css';
import '../../css/l/l8mf0bcpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x1ob6mbwy"/><path class="l8mf0bcpz"/><line x1="17.41" x2="19.07" y1="5.47" y2="3.1"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eggplant" /></template>
