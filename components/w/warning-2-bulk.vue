<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zbiz9tbfq.css';
import '../../css/n/nphye9j3p.css';
import '../../css/x/xmcbcbbmh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zbiz9tbfq"/><path class="nphye9j3p"/><path class="xmcbcbbmh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:warning-2-bulk" /></template>
