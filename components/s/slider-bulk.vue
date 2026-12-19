<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ixex5vbkg.css';
import '../../css/k/kwuq4tb5a.css';
import '../../css/n/n6rvhxnwc.css';
import '../../css/h/haiqryniw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ixex5vbkg"/><path class="kwuq4tb5a"/><path class="n6rvhxnwc"/><path class="haiqryniw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-bulk" /></template>
