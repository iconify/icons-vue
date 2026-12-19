<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hz5q5hjkc.css';
import '../../css/h/hyey7hbcb.css';
import '../../css/o/ou8_i9boj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hz5q5hjkc"/><path class="hyey7hbcb"/><path class="ou8_i9boj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ship-bulk" /></template>
