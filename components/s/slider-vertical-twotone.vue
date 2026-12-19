<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gugq_vbkd.css';
import '../../css/p/pqzhombfs.css';
import '../../css/q/q5vamgbmr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gugq_vbkd"/><path class="pqzhombfs"/><path class="q5vamgbmr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-vertical-twotone" /></template>
