<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qkyfnnbsc.css';
import '../../css/c/cjm1etbdq.css';
import '../../css/q/q_etlubrm.css';
import '../../css/d/d3mqqbc3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qkyfnnbsc"/><path class="cjm1etbdq"/><path class="q_etlubrm"/><path class="d3mqqbc3n"/><path class="qkyfnnbsc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:turntable-duotone" /></template>
