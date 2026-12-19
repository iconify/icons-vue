<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jg7ueyr1x.css';
import '../../css/z/zqjpl1b7b.css';
import '../../css/x/xfb3r5usd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jg7ueyr1x"/><path class="zqjpl1b7b"/><path class="xfb3r5usd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:backward-10-seconds-bold" /></template>
