<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/z0b6c2ukf.css';
import '../../css/n/nl5a1j-mu.css';
import '../../css/n/n7o2wnzsv.css';
import '../../css/j/j2o1t1flu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0b6c2ukf"/><path class="nl5a1j-mu"/><path class="n7o2wnzsv"/><path class="j2o1t1flu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-gantt" /></template>
