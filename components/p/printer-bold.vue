<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e8bh28blh.css';
import '../../css/p/piuf-pgpr.css';
import '../../css/o/od_c4bcce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e8bh28blh"/><path class="piuf-pgpr"/><path class="od_c4bcce"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:printer-bold" /></template>
