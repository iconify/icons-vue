<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gdlu72wgk.css';
import '../../css/u/u-nla-rff.css';
import '../../css/o/o7hjfebos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gdlu72wgk"/><path class="u-nla-rff"/><path class="o7hjfebos"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:graph-broken" /></template>
