<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ik1skjm5h.css';
import '../../css/n/nlncn2brd.css';
import '../../css/f/fyuc60siu.css';
import '../../css/u/ub17vrbsg.css';
import '../../css/q/q6m0wnhgt.css';
import '../../css/o/oduwugbpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ik1skjm5h"/><path class="nlncn2brd"/><path class="fyuc60siu"/><path class="ub17vrbsg"/><path class="q6m0wnhgt"/><path class="oduwugbpp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-item-outline" /></template>
