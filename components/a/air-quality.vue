<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/juvgoabmr.css';
import '../../css/g/g1ax1jp1q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="juvgoabmr"/><line x1="10.75" x2="15.5" y1="11" y2="7.4"/><path class="g1ax1jp1q"/><line x1="3" x2="8" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:air-quality" /></template>
