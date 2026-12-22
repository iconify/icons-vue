<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/c/c2vqpoq4q.css';
import '../../css/i/izf34abbt.css';
import '../../css/l/ll0_pmbnx.css';
import '../../css/n/nhr00lb1e.css';
import '../../css/y/yx2eldbgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="c2vqpoq4q"/><path class="izf34abbt"/><path class="ll0_pmbnx"/><path class="nhr00lb1e"/><path class="yx2eldbgo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:calendar-days" /></template>
