<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dmzu3ubtm.css';
import '../../css/z/zq57zebnr.css';
import '../../css/h/hv18gi-lj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dmzu3ubtm"/><path class="zq57zebnr"/><path class="hv18gi-lj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wifi" /></template>
