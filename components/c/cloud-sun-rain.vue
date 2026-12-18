<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hwi-7ig_p.css';
import '../../css/j/j-84pdbzq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hwi-7ig_p"/><line x1="5.07" x2="4.36" y1="11.43" y2="12.14"/><line x1="3.75" x2="2.75" y1="8.25" y2="8.25"/><line x1="5.07" x2="4.36" y1="5.07" y2="4.36"/><line x1="8.25" x2="8.25" y1="3.75" y2="2.75"/><line x1="11.43" x2="12.14" y1="5.07" y2="4.36"/><path class="j-84pdbzq"/><line x1="11" x2="10" y1="18.5" y2="21"/><line x1="14.5" x2="13.5" y1="18.5" y2="21"/><line x1="18" x2="17" y1="18.5" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-sun-rain" /></template>
