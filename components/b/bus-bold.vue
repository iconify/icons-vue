<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f3ezcwbfp.css';
import '../../css/v/vbsbq4bno.css';
import '../../css/q/qzo1_cchm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f3ezcwbfp"/><path class="vbsbq4bno"/><path class="qzo1_cchm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bus-bold" /></template>
