<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/irw5ehsqm.css';
import '../../css/e/ecc2ugbos.css';
import '../../css/m/mzqjwfbpc.css';
import '../../css/g/g56bh1bhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="irw5ehsqm"/><path class="ecc2ugbos"/><path class="mzqjwfbpc"/><path class="g56bh1bhs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-status-outline" /></template>
