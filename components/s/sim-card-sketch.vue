<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jx3g7zbss.css';
import '../../css/z/zm9yhv7kg.css';
import '../../css/a/aw6p91bnc.css';
import '../../css/y/ysyy5tbkp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jx3g7zbss"/><path class="wm-a zm9yhv7kg"/><path class="aw6p91bnc wm-k"/><path class="wm-a ysyy5tbkp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sim-card-sketch" /></template>
