<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/uyyl9tyoq.css';
import '../../css/y/yifxxdboj.css';
import '../../css/f/f5ejbd6vb.css';
import '../../css/t/tc_33k29k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="uyyl9tyoq"/><path class="wm-s yifxxdboj"/><path class="f5ejbd6vb wm-k"/><path class="tc_33k29k wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:phone-plus-sketch" /></template>
