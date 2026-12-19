<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e3--csbus.css';
import '../../css/q/q9_m3jb2i.css';
import '../../css/q/q7_3gel7a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e3--csbus"/><path class="q9_m3jb2i"/><path class="q7_3gel7a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:battery-charging-bulk" /></template>
