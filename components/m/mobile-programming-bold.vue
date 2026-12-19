<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rs_2lm3cv.css';
import '../../css/c/cgo3-4lly.css';
import '../../css/i/ir5gm-nvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rs_2lm3cv"/><path class="cgo3-4lly"/><path class="ir5gm-nvd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mobile-programming-bold" /></template>
