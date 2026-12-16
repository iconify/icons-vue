<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/d/dhsf_obcx.css';
import '../../css/n/nio0082ra.css';
import '../../css/q/qd-fhv83b.css';
import '../../css/o/o3p4ujbqb.css';
import '../../css/s/s9a8x6hux.css';
import '../../css/z/z1phm5v1x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="dhsf_obcx"/><path class="nio0082ra wm-a"/><path class="qd-fhv83b wm-s"/><path class="o3p4ujbqb wm-k"/><path class="s9a8x6hux wm-a"/><path class="wm-s z1phm5v1x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:copy-plus-sketch" /></template>
