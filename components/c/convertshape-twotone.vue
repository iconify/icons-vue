<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/blynrkbcr.css';
import '../../css/w/wdz0exblv.css';
import '../../css/d/dmnwtybho.css';
import '../../css/j/jkpt-f00q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="blynrkbcr"/><path class="wdz0exblv"/><path class="dmnwtybho"/><path class="jkpt-f00q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:convertshape-twotone" /></template>
