<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/lnxtzxh1a.css';
import '../../css/p/p5vicub1t.css';
import '../../css/i/itpnk2ley.css';
import '../../css/o/ol60j4fmr.css';
import '../../css/f/f86q_5yiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="lnxtzxh1a wm-k"/><path class="p5vicub1t wm-s"/><path class="itpnk2ley wm-shadow"/><path class="ol60j4fmr wm-k"/><path class="f86q_5yiw wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:user-round-plus-engrave" /></template>
