<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/desm6yxpu.css';
import '../../css/m/mjftn2inb.css';
import '../../css/z/z-vu8-p5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="desm6yxpu"/><path class="mjftn2inb"/><line x1="2.75" x2="21.25" y1="20.5" y2="20.5"/><path class="z-vu8-p5g"/><line x1="7.75" x2="7.75" y1="6.5" y2="16"/><line x1="16.25" x2="16.25" y1="6.5" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:storage-tank" /></template>
