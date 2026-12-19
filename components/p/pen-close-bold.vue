<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vd8knob0s.css';
import '../../css/k/kyer7i0mv.css';
import '../../css/d/dsm1y1bxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vd8knob0s"/><path class="kyer7i0mv"/><path class="dsm1y1bxp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:pen-close-bold" /></template>
