<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mfkbj3byg.css';
import '../../css/g/gr2zdlwph.css';
import '../../css/j/je6zq0ydt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mfkbj3byg"/><path class="gr2zdlwph"/><path class="je6zq0ydt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:layer-bold" /></template>
