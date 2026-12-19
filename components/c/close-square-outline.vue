<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/v53k9cbhz.css';
import '../../css/j/jq58uvbtg.css';
import '../../css/e/ew6244cld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="v53k9cbhz"/><path class="jq58uvbtg"/><path class="ew6244cld"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:close-square-outline" /></template>
