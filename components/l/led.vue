<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sbfek9byd.css';
import '../../css/f/frgltzb-q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sbfek9byd"/><line x1="6" x2="18" y1="13" y2="13"/><line x1="10" x2="10" y1="13" y2="21"/><line x1="14" x2="14" y1="13" y2="18.5"/><path class="frgltzb-q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:led" /></template>
