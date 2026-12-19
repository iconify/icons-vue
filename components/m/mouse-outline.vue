<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cilxpwbyj.css';
import '../../css/w/w80h16b1t.css';
import '../../css/r/rv5s6abpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cilxpwbyj"/><path class="w80h16b1t"/><path class="rv5s6abpk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mouse-outline" /></template>
