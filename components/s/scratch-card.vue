<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hjpy2fbbt.css';
import '../../css/o/olak4b4ov.css';
import '../../css/x/xhflx0cfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hjpy2fbbt"/><path class="olak4b4ov"/><line x1="6" x2="10" y1="13" y2="13"/><circle class="xhflx0cfj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scratch-card" /></template>
