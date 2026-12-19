<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cen3aibkt.css';
import '../../css/c/ctrl_yvii.css';
import '../../css/g/gshymfblm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cen3aibkt"/><path class="ctrl_yvii"/><path class="gshymfblm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-play-bulk" /></template>
