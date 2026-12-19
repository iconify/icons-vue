<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/q/qc5untb6j.css';
import '../../css/x/xd1n9vbgg.css';
import '../../css/e/e928n9fpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qc5untb6j"/><path class="xd1n9vbgg"/><path class="e928n9fpg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lock-slash-bold" /></template>
