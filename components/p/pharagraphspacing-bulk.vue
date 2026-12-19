<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r4lcodbav.css';
import '../../css/c/cmjzm9yqp.css';
import '../../css/g/gkdn2dbmx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r4lcodbav"/><path class="cmjzm9yqp"/><path class="gkdn2dbmx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:pharagraphspacing-bulk" /></template>
