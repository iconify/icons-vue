<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/lt4qyzewz.css';
import '../../css/t/tpsb2118p.css';
import '../../css/a/acp1sibuh.css';
import '../../css/a/aghabdc3x.css';
import '../../css/r/rfrj91tvg.css';
import '../../css/a/a72-vcbbk.css';
import '../../css/u/uy9x_eb7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="lt4qyzewz wm-k"/><path class="tpsb2118p wm-a"/><path class="acp1sibuh wm-s"/><path class="aghabdc3x wm-shadow"/><path class="rfrj91tvg wm-k"/><path class="a72-vcbbk wm-a"/><path class="uy9x_eb7x wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lighthouse-engrave" /></template>
