<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v2dfzwbba.css';
import '../../css/h/hj_f73t7q.css';
import '../../css/c/ctqfphdch.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v2dfzwbba wm-k"/><path class="hj_f73t7q wm-k"/><path class="ctqfphdch wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:whale" /></template>
