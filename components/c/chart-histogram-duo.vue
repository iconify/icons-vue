<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/ab7jxqxxs.css';
import '../../css/c/cw36_6mco.css';
import '../../css/s/st1o7jbzr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ab7jxqxxs"/><path class="cw36_6mco wm-a"/><path class="st1o7jbzr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-histogram-duo" /></template>
