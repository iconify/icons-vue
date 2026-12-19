<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g76bw6b8m.css';
import '../../css/c/c1p17b2xx.css';
import '../../css/k/kg5044boo.css';
import '../../css/r/r5xwg2dtx.css';
import '../../css/i/ib-s6sjrv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g76bw6b8m"/><path class="c1p17b2xx"/><path class="kg5044boo"/><path class="r5xwg2dtx"/><path class="ib-s6sjrv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:python-outline" /></template>
