<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i58vyeb_g.css';
import '../../css/c/cmeu_xb7n.css';
import '../../css/x/x29hdtbgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i58vyeb_g"/><path class="cmeu_xb7n"/><path class="x29hdtbgs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:camera-slash-bold" /></template>
