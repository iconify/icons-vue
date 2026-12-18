<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o583htbnd.css';
import '../../css/z/zr8ze3fet.css';
import '../../css/x/x1455jvuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o583htbnd"/><line x1="12" x2="12" y1="18.5" y2="21.25"/><path class="zr8ze3fet"/><path class="x1455jvuw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:radish" /></template>
