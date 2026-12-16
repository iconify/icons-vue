<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/i-slfbbbd.css';
import '../../css/j/jz53q1bjw.css';
import '../../css/l/ldu9_mtko.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="i-slfbbbd"/><path class="jz53q1bjw wm-a"/><path class="ldu9_mtko"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:clover-duo" /></template>
