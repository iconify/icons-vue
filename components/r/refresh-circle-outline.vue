<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/muh2glplc.css';
import '../../css/l/ld-oracet.css';
import '../../css/y/yvro64bwf.css';
import '../../css/d/drvsk_b-l.css';
import '../../css/o/oinep1bvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="muh2glplc"/><path class="ld-oracet"/><path class="yvro64bwf"/><path class="drvsk_b-l"/><path class="oinep1bvd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-circle-outline" /></template>
