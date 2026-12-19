<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/aqprzfb-x.css';
import '../../css/d/dpgjqcbcr.css';
import '../../css/t/twtcwdbwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="aqprzfb-x"/><path class="dpgjqcbcr"/><path class="twtcwdbwm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:copy-success" /></template>
