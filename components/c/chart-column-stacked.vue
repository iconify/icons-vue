<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/c/com_qxfmn.css';
import '../../css/h/h4pi03bmp.css';
import '../../css/m/m8hyyfbac.css';
import '../../css/n/n-gu3ybuv.css';
import '../../css/l/lt78tklho.css';
import '../../css/c/c9fm3tbcq.css';
import '../../css/o/onr0z3bwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="com_qxfmn"/><path class="h4pi03bmp"/><path class="m8hyyfbac"/><path class="n-gu3ybuv"/><path class="lt78tklho"/><path class="c9fm3tbcq"/><path class="onr0z3bwo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-column-stacked" /></template>
