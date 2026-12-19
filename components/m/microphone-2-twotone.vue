<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a18mbdcmr.css';
import '../../css/u/uykpv5b8d.css';
import '../../css/g/gvdhlhoet.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/a/aez92vb3d.css';
import '../../css/o/obcs1cbgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a18mbdcmr"/><path class="uykpv5b8d"/><path class="gvdhlhoet"/><g class="n52mgrb1s"><path class="aez92vb3d"/><path class="obcs1cbgf"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:microphone-2-twotone" /></template>
