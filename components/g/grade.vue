<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/g/g1bwnabrk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><path class="g1bwnabrk"/><line x1="7.45" x2="11.05" y1="13.25" y2="13.25"/><line x1="16" x2="16" y1="9.5" y2="14.5"/><line x1="13.5" x2="18.5" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:grade" /></template>
