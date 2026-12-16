<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/va2715_gk.css';
import '../../css/d/d03s91b5f.css';
import '../../css/u/uy9x_eb7x.css';
import '../../css/r/rfrj91tvg.css';
import '../../css/a/a72-vcbbk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="va2715_gk"/><path class="d03s91b5f wm-a"/><path class="uy9x_eb7x wm-s"/><path class="rfrj91tvg"/><path class="a72-vcbbk wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lighthouse-duo" /></template>
