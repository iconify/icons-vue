<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cy1_vgb5e.css';
import '../../css/x/xr401cbmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cy1_vgb5e"/><path class="xr401cbmz"/><line x1="12" x2="12" y1="3" y2="6.5"/><line x1="7.5" x2="8.75" y1="4.5" y2="7"/><line x1="16.5" x2="15.25" y1="4.5" y2="7"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:volcano" /></template>
