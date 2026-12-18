<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fug8rmprs.css';
import '../../css/c/cp7h2cdhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fug8rmprs"/><path class="cp7h2cdhg"/><line x1="12" x2="12.75" y1="5.08" y2="2.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tomato" /></template>
