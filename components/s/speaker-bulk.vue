<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e6-g3fbki.css';
import '../../css/i/i125ewlen.css';
import '../../css/l/lonia86hj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e6-g3fbki"/><path class="i125ewlen"/><path class="lonia86hj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:speaker-bulk" /></template>
