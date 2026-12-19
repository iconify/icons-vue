<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cxn_xp04u.css';
import '../../css/i/i_k4w9bvv.css';
import '../../css/g/ga8cr0bfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cxn_xp04u"/><path class="i_k4w9bvv"/><path class="ga8cr0bfm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-card-bold" /></template>
