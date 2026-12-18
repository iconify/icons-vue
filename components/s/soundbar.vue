<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dh17gvbhp.css';
import '../../css/m/mrn31ub0w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dh17gvbhp"/><line x1="7" x2="17" y1="15.5" y2="15.5"/><path class="mrn31ub0w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:soundbar" /></template>
