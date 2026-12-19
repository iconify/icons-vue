<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/muh2glplc.css';
import '../../css/s/sg52v7nez.css';
import '../../css/c/cl9a4ewns.css';
import '../../css/p/pi4pvc2kr.css';
import '../../css/h/h142cv_cl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="muh2glplc"/><path class="sg52v7nez"/><path class="cl9a4ewns"/><path class="pi4pvc2kr"/><path class="h142cv_cl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:calendar-circle-outline" /></template>
