<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yrr32bbux.css';
import '../../css/a/a03byw24p.css';
import '../../css/c/cir84wb_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yrr32bbux"/><path class="a03byw24p"/><path class="cir84wb_f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shield-slash-outline" /></template>
