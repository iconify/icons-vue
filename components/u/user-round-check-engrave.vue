<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/lnxtzxh1a.css';
import '../../css/v/vfmfabckk.css';
import '../../css/q/qadzjl4bq.css';
import '../../css/o/ol60j4fmr.css';
import '../../css/f/f5cf9ixua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="lnxtzxh1a wm-k"/><path class="vfmfabckk wm-s"/><path class="qadzjl4bq wm-shadow"/><path class="ol60j4fmr wm-k"/><path class="f5cf9ixua wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:user-round-check-engrave" /></template>
