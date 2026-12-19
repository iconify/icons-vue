<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rukdrgscr.css';
import '../../css/w/wuhgv8bir.css';
import '../../css/r/r7nza1b3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rukdrgscr"/><path class="wuhgv8bir"/><path class="r7nza1b3q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:health-bulk" /></template>
