<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/c/com_qxfmn.css';
import '../../css/t/tf3ezeuxn.css';
import '../../css/x/x_cjzebky.css';
import '../../css/h/html0lwho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="com_qxfmn"/><path class="tf3ezeuxn"/><path class="x_cjzebky"/><path class="html0lwho"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-gantt" /></template>
