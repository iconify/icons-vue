<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cxsbytbra.css';
import '../../css/m/mkrn8lbjm.css';
import '../../css/y/y8koknbkr.css';
import '../../css/i/is8r5ibtx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cxsbytbra"/><path class="mkrn8lbjm"/><path class="y8koknbkr"/><path class="is8r5ibtx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:card-bulk" /></template>
