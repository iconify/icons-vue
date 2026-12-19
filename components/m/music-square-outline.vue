<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/d/dxw7i3bvv.css';
import '../../css/v/vmht8accz.css';
import '../../css/d/dvd9w4bpp.css';
import '../../css/v/vkr288b6v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="dxw7i3bvv"/><path class="vmht8accz"/><path class="dvd9w4bpp"/><path class="vkr288b6v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:music-square-outline" /></template>
