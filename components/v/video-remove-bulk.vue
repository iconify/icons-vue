<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gt_0d1bjn.css';
import '../../css/q/qzyum5-6f.css';
import '../../css/g/g5fo3rhkx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gt_0d1bjn"/><path class="qzyum5-6f"/><path class="g5fo3rhkx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:video-remove-bulk" /></template>
