<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/is7p6owsa.css';
import '../../css/q/qm39cwopb.css';
import '../../css/u/ucoc9gb0v.css';
import '../../css/l/ljeitrr-k.css';
import '../../css/l/lh2tmfb_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="is7p6owsa wm-k"/><path class="qm39cwopb wm-s"/><path class="ucoc9gb0v wm-shadow"/><path class="ljeitrr-k wm-k"/><path class="lh2tmfb_f wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:user-key-engrave" /></template>
