<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/lj_1aqb0p.css';
import '../../css/f/fne-9wbyu.css';
import '../../css/l/lwbhbcc3o.css';
import '../../css/c/clk5k7cfm.css';
import '../../css/j/jraeqt6pe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="lj_1aqb0p wm-k"/><path class="fne-9wbyu wm-a"/><path class="lwbhbcc3o wm-shadow"/><path class="clk5k7cfm wm-k"/><path class="jraeqt6pe wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:send-to-back-engrave" /></template>
