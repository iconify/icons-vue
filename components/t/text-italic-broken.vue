<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxuoq2znr.css';
import '../../css/w/wr5op1b0a.css';
import '../../css/p/p_1g7dsgg.css';
import '../../css/w/w5brfqcut.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxuoq2znr"/><path class="wr5op1b0a"/><path class="p_1g7dsgg"/><path class="w5brfqcut"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:text-italic-broken" /></template>
