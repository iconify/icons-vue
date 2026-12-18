<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jvbnkg3py.css';
import '../../css/z/zrd_t2btl.css';
import '../../css/a/awb-metkv.css';
import '../../css/r/rz10nfu9s.css';
import '../../css/o/onh3xi2wl.css';
import '../../css/i/iplcc_bhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jvbnkg3py"/><path class="zrd_t2btl"/><path class="awb-metkv"/><path class="rz10nfu9s"/><path class="onh3xi2wl"/><path class="iplcc_bhl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:basket-add" /></template>
