<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/l/llp-ktbhk.css';
import '../../css/v/vx2jydtyx.css';
import '../../css/h/harmatb1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGsRgUVP6T" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="llp-ktbhk"/></mask><g mask="url(#SVGsRgUVP6T)"><path class="vx2jydtyx"/><path class="harmatb1d"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pyramid-filled" /></template>
