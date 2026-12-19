<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z_6n1gbbr.css';
import '../../css/y/yrb0e4b-m.css';
import '../../css/x/x4edmvb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z_6n1gbbr"/><path class="yrb0e4b-m"/><path class="x4edmvb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:received-bulk" /></template>
