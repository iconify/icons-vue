<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/l9o74obxp.css';
import '../../css/i/ij3djtbus.css';
import '../../css/e/e2vu4l5ay.css';
import '../../css/c/cw36_6mco.css';
import '../../css/s/st1o7jbzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="l9o74obxp wm-k"/><path class="ij3djtbus wm-a"/><path class="e2vu4l5ay wm-shadow"/><path class="cw36_6mco wm-a"/><path class="st1o7jbzr wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-histogram-engrave" /></template>
