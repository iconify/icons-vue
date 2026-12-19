<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m-n-1qzlv.css';
import '../../css/l/le_y9uf0g.css';
import '../../css/l/lou8h6wur.css';
import '../../css/o/ogh2ycb6p.css';
import '../../css/c/cruwo87sa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m-n-1qzlv"/><path class="le_y9uf0g"/><path class="lou8h6wur"/><path class="ogh2ycb6p"/><path class="cruwo87sa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:color-swatch-twotone" /></template>
