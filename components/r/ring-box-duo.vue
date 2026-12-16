<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lr2ju7bih.css';
import '../../css/v/vw5egxb6m.css';
import '../../css/u/ubtwd_xbm.css';
import '../../css/x/xvag892ti.css';
import '../../css/w/wfk1dw3gg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lr2ju7bih"/><path class="vw5egxb6m"/><path class="ubtwd_xbm wm-a"/><path class="wm-s xvag892ti"/><path class="wfk1dw3gg wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ring-box-duo" /></template>
