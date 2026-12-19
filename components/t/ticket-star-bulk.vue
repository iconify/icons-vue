<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/do1b4036x.css';
import '../../css/l/l1e99xvwp.css';
import '../../css/d/dimtsbcis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="do1b4036x"/><path class="l1e99xvwp"/><path class="dimtsbcis"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ticket-star-bulk" /></template>
