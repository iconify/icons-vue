<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fexp0celr.css';
import '../../css/t/t3q15dodw.css';
import '../../css/l/l5iyg5bpp.css';
import '../../css/m/m8z3z_gvu.css';
import '../../css/u/uhylgybmb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fexp0celr"/><path class="t3q15dodw"/><path class="l5iyg5bpp"/><path class="m8z3z_gvu"/><path class="uhylgybmb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:calendar-circle-broken" /></template>
