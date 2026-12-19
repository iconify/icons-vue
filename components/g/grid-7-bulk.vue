<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lyhe2jbfr.css';
import '../../css/m/mh8g7abxm.css';
import '../../css/p/ppvziabfy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lyhe2jbfr"/><path class="mh8g7abxm"/><path class="ppvziabfy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:grid-7-bulk" /></template>
