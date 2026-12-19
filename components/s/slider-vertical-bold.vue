<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vl1-gdb_s.css';
import '../../css/e/egd39zcng.css';
import '../../css/i/iok34csrh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vl1-gdb_s"/><path class="egd39zcng"/><path class="iok34csrh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-vertical-bold" /></template>
