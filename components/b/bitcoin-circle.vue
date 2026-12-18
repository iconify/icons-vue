<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vl18jnbyj.css';
import '../../css/a/a5_8u5bax.css';
import '../../css/t/tzh5caboi.css';
import '../../css/n/np9tbwbgf.css';
import '../../css/y/yjo1n5mis.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vl18jnbyj"/><path class="a5_8u5bax"/><path class="tzh5caboi"/><path class="np9tbwbgf"/><path class="yjo1n5mis"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bitcoin-circle" /></template>
