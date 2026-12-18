<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z1ex9sbsj.css';
import '../../css/r/rnndctbjc.css';
import '../../css/e/e-7jirbmx.css';
import '../../css/z/zel46xb_o.css';
import '../../css/f/fd-vc91vs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="z1ex9sbsj"/><circle class="rnndctbjc"/><circle class="e-7jirbmx"/><circle class="zel46xb_o"/><line x1="6.5" x2="6.5" y1="7.25" y2="9.75"/><line x1="6.5" x2="6.5" y1="14.25" y2="16.75"/><path class="fd-vc91vs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:git-graph" /></template>
