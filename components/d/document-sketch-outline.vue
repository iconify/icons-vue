<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g56bh1bhs.css';
import '../../css/s/s0jv_x9xo.css';
import '../../css/j/j3c8g4l3l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g56bh1bhs"/><path class="s0jv_x9xo"/><path class="j3c8g4l3l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-sketch-outline" /></template>
