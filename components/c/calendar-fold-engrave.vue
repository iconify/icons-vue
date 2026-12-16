<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/o95w11bbw.css';
import '../../css/e/e-m2s-bps.css';
import '../../css/c/cy8tdebef.css';
import '../../css/l/l9tv2muxb.css';
import '../../css/r/rdx3t-trn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="o95w11bbw wm-k"/><path class="e-m2s-bps wm-a"/><path class="cy8tdebef wm-shadow"/><path class="l9tv2muxb wm-k"/><path class="rdx3t-trn wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-fold-engrave" /></template>
