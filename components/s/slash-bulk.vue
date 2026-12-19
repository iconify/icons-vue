<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/y59ksttar.css';
import '../../css/q/qh4uvgxuy.css';
import '../../css/e/e4huvq9ck.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="y59ksttar"/><path class="qh4uvgxuy"/><path class="e4huvq9ck"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slash-bulk" /></template>
