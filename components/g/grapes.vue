<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w595rcb-u.css';
import '../../css/m/mu07i8bjv.css';
import '../../css/z/zf67bfbzs.css';
import '../../css/c/cyk625bba.css';
import '../../css/v/vffo6db3o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="w595rcb-u"/><path class="mu07i8bjv"/><path class="zf67bfbzs"/><path class="cyk625bba"/><path class="vffo6db3o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:grapes" /></template>
