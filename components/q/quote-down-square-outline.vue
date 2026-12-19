<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/k/kwsgp163g.css';
import '../../css/z/zq543t24i.css';
import '../../css/d/djypufbfr.css';
import '../../css/w/wom0t4mad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="kwsgp163g"/><path class="zq543t24i"/><path class="djypufbfr"/><path class="wom0t4mad"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:quote-down-square-outline" /></template>
