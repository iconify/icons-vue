<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e1fgo1b4y.css';
import '../../css/w/we0v54amc.css';
import '../../css/d/djhxreb6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e1fgo1b4y"/><path class="we0v54amc"/><path class="djhxreb6k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:eos-eos-bold" /></template>
