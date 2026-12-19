<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qf5mjib5k.css';
import '../../css/h/h6js0zbig.css';
import '../../css/t/tfbfo5bqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qf5mjib5k"/><path class="h6js0zbig"/><path class="tfbfo5bqi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:favorite-chart-outline" /></template>
