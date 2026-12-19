<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i_k2bdccx.css';
import '../../css/n/nnxb4bbzl.css';
import '../../css/r/rsxmkuf-w.css';
import '../../css/r/rfg9sihol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i_k2bdccx"/><path class="nnxb4bbzl"/><path class="rsxmkuf-w"/><path class="rfg9sihol"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:home-trend-up-broken" /></template>
