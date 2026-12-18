<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qxgb_dxvh.css';
import '../../css/g/gzjvl8xas.css';
import '../../css/n/nvdcf0o7d.css';
import '../../css/r/rytnqh4-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qxgb_dxvh"/><path class="gzjvl8xas"/><path class="nvdcf0o7d"/><path class="rytnqh4-o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:text-ai" /></template>
