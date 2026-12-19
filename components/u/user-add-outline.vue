<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/nc72ohbfs.css';
import '../../css/i/ihxf82bnh.css';
import '../../css/w/wzmz2sbfm.css';
import '../../css/l/l59_7ebbg.css';
import '../../css/j/jaz7j9b6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nc72ohbfs"/><path class="ihxf82bnh"/><path class="wzmz2sbfm"/><path class="l59_7ebbg"/><path class="jaz7j9b6g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-add-outline" /></template>
