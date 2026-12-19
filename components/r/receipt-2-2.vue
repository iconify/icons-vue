<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mi2ev9yqz.css';
import '../../css/t/t7rwmwknx.css';
import '../../css/m/mglveghgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mi2ev9yqz"/><path class="t7rwmwknx"/><path class="mglveghgd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-2-2" /></template>
