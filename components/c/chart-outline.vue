<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/do550rbom.css';
import '../../css/i/iw28ve5ty.css';
import '../../css/c/cti53mcuw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="do550rbom"/><path class="iw28ve5ty"/><path class="cti53mcuw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chart-outline" /></template>
