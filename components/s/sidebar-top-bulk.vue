<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/arkmrow5g.css';
import '../../css/w/wcu83dbud.css';
import '../../css/v/vnptxpimu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="arkmrow5g"/><path class="wcu83dbud"/><path class="vnptxpimu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sidebar-top-bulk" /></template>
