<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a6ml_w6ex.css';
import '../../css/w/waawfgbch.css';
import '../../css/t/twtcwdbwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a6ml_w6ex"/><path class="waawfgbch"/><path class="twtcwdbwm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:copy-success-broken" /></template>
