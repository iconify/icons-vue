<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p2urnh4gc.css';
import '../../css/j/jo7s8zz_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p2urnh4gc"/><path class="jo7s8zz_p"/><line x1="12" x2="12" y1="2.75" y2="4.25"/><line x1="3" x2="4.25" y1="4.25" y2="5.5"/><line x1="21" x2="19.75" y1="4.25" y2="5.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hands-up" /></template>
