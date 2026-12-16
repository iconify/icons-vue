<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vwvt_0bfz.css';
import '../../css/b/bx2qcvb_v.css';
import '../../css/s/swp11hbpb.css';
import '../../css/p/pxgrn4llj.css';
import '../../css/u/ulbd6sf2j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vwvt_0bfz"/><path class="bx2qcvb_v wm-a"/><path class="swp11hbpb wm-a"/><path class="pxgrn4llj"/><path class="ulbd6sf2j wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tablet-smartphone-duo" /></template>
