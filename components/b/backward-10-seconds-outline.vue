<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/kf861cbkw.css';
import '../../css/r/rcgpzrsgw.css';
import '../../css/r/rrt40guao.css';
import '../../css/x/xfb3r5usd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kf861cbkw"/><path class="rcgpzrsgw"/><path class="rrt40guao"/><path class="xfb3r5usd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:backward-10-seconds-outline" /></template>
