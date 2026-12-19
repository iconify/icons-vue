<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yrlzotbcr.css';
import '../../css/a/ath5u6ydn.css';
import '../../css/a/ame31xb3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yrlzotbcr"/><path class="ath5u6ydn"/><path class="ame31xb3f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-text-outline" /></template>
