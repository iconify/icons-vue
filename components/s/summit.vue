<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u_6mshb_j.css';
import '../../css/j/jeopx0gxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u_6mshb_j"/><line x1="10.5" x2="10.5" y1="9.5" y2="3"/><path class="jeopx0gxr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:summit" /></template>
