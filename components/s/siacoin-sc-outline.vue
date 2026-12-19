<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m2r18pbyn.css';
import '../../css/l/la54dv5xf.css';
import '../../css/a/a5yjidufv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m2r18pbyn"/><path class="la54dv5xf"/><path class="a5yjidufv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:siacoin-sc-outline" /></template>
