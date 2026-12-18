<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gsljs4bjq.css';
import '../../css/l/l5ajex2ph.css';
import '../../css/o/ozul86ofh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gsljs4bjq"/><circle class="l5ajex2ph"/><circle class="ozul86ofh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paint-splatter" /></template>
