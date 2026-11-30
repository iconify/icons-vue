<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/z/z0b6c2ukf.css';
import '../../css/s/sby2hj0hk.css';
import '../../css/e/ezf1a9bqf.css';
import '../../css/i/iriy5nb6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="z0b6c2ukf"/><path class="sby2hj0hk"/><path class="ezf1a9bqf"/><path class="iriy5nb6m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-column-decreasing" /></template>
