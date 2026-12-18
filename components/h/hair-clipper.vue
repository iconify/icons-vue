<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ep6_1obbs.css';
import '../../css/t/t4ztcw-bw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ep6_1obbs"/><line x1="6.25" x2="17.75" y1="8.5" y2="8.5"/><path class="t4ztcw-bw"/><line x1="12" x2="12" y1="12" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hair-clipper" /></template>
