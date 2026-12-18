<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/oih00xjoi.css';
import '../../css/a/aul60jrbk.css';
import '../../css/e/e81alkboc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oih00xjoi"/><circle class="aul60jrbk"/><line x1="10.25" x2="21" y1="20.25" y2="18.25"/><path class="e81alkboc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chameleon" /></template>
