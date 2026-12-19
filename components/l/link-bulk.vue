<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/npqhigm9x.css';
import '../../css/x/xgbtrbcdy.css';
import '../../css/y/y4rkxjiry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="npqhigm9x"/><path class="xgbtrbcdy"/><path class="y4rkxjiry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:link-bulk" /></template>
