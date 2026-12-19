<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/t86d_oa_c.css';
import '../../css/c/cwb74ub9x.css';
import '../../css/p/pa90epzad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="t86d_oa_c"/><path class="cwb74ub9x"/><path class="pa90epzad"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-horizontal-outline" /></template>
