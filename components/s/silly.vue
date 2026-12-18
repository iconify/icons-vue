<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/l/lzv0xjbga.css';
import '../../css/m/m_r0_ib6g.css';
import '../../css/n/nxg-iebtq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="lzv0xjbga"/><circle class="m_r0_ib6g"/><line x1="8" x2="16" y1="14" y2="14"/><path class="nxg-iebtq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:silly" /></template>
