<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/njp-h8big.css';
import '../../css/u/u0xjm1b3d.css';
import '../../css/q/qzmwuqcmc.css';
import '../../css/i/ioqs53mtr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="njp-h8big"/><path class="u0xjm1b3d"/><path class="qzmwuqcmc"/><path class="ioqs53mtr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wifi-twotone" /></template>
