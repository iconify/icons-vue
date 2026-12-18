<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/pjy2_uo1h.css';
import '../../css/z/zgt1prbul.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pjy2_uo1h"/><rect class="zgt1prbul"/><line x1="9.5" x2="14.5" y1="11.5" y2="11.5"/><line x1="12" x2="12" y1="15" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:display-cable" /></template>
