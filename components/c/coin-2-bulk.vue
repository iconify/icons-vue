<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uxuvs8bmc.css';
import '../../css/f/fyvtux-mk.css';
import '../../css/k/k9_i_vbns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uxuvs8bmc"/><path class="fyvtux-mk"/><path class="k9_i_vbns"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:coin-2-bulk" /></template>
