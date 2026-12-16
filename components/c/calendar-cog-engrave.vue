<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hx_kwqfyt.css';
import '../../css/s/sblmnpbmb.css';
import '../../css/o/ox1k83zjf.css';
import '../../css/e/e0u8ukhal.css';
import '../../css/w/w1g_w1bro.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hx_kwqfyt wm-k"/><path class="sblmnpbmb wm-a"/><path class="ox1k83zjf wm-shadow"/><path class="e0u8ukhal wm-k"/><path class="w1g_w1bro wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-cog-engrave" /></template>
