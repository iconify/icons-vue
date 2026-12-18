<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/l/lcgbj077i.css';
import '../../css/f/f5v1ucctw.css';
import '../../css/m/msocp7btw.css';
import '../../css/l/l4hijeb0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="lcgbj077i"/><circle class="f5v1ucctw"/><circle class="msocp7btw"/><circle class="l4hijeb0l"/><line x1="11" x2="15.5" y1="11" y2="11"/><line x1="11" x2="13.5" y1="14.25" y2="14.25"/><line x1="11" x2="15.5" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:file-log" /></template>
