<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/b/b6bz4kjfo.css';
import '../../css/l/la-ihnesj.css';
import '../../css/l/l0sh2rdoq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><line x1="7.5" x2="10.25" y1="6.75" y2="5.5"/><line x1="16.5" x2="13.75" y1="6.75" y2="5.5"/><circle class="b6bz4kjfo"/><circle class="la-ihnesj"/><path class="l0sh2rdoq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pleading" /></template>
