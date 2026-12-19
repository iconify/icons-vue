<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ng0pzovye.css';
import '../../css/i/i_36pd0rb.css';
import '../../css/i/irbr_wb2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ng0pzovye"/><path class="i_36pd0rb"/><path class="irbr_wb2n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:element-1-broken" /></template>
