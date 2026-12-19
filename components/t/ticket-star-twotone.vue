<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xgc2ttbtk.css';
import '../../css/t/tl0cws_xh.css';
import '../../css/d/dfwvd002i.css';
import '../../css/z/zx_e8abjn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xgc2ttbtk"/><path class="tl0cws_xh"/><path class="dfwvd002i"/><path class="zx_e8abjn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-star-twotone" /></template>
