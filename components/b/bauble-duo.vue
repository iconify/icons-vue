<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d6ovf7gsf.css';
import '../../css/d/drk_w7zsk.css';
import '../../css/h/h1xs4-ama.css';
import '../../css/y/y0ejhwbvh.css';
import '../../css/x/xk-i_fb4i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><circle class="d6ovf7gsf"/><path class="drk_w7zsk"/><path class="h1xs4-ama wm-deco"/><path class="y0ejhwbvh"/><path class="wm-shine xk-i_fb4i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bauble-duo" /></template>
