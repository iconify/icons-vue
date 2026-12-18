<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jqju40boj.css';
import '../../css/g/gywajewap.css';
import '../../css/y/y0wsxxnkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jqju40boj"/><path class="gywajewap"/><circle class="y0wsxxnkt"/><line x1="13.4" x2="16" y1="15.4" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:customs" /></template>
