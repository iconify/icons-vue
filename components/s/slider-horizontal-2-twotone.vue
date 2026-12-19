<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/moa-qlytm.css';
import '../../css/u/u0e1-vdfg.css';
import '../../css/r/rd_7s2bmd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="moa-qlytm"/><path class="u0e1-vdfg"/><path class="rd_7s2bmd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-horizontal-2-twotone" /></template>
