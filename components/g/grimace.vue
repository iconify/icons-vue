<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/l/lzv0xjbga.css';
import '../../css/m/m_r0_ib6g.css';
import '../../css/b/bn4wbzg3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="lzv0xjbga"/><circle class="m_r0_ib6g"/><rect class="bn4wbzg3v"/><line x1="6.5" x2="17.5" y1="15.75" y2="15.75"/><line x1="10" x2="10" y1="13" y2="18.5"/><line x1="14" x2="14" y1="13" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:grimace" /></template>
