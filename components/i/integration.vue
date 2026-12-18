<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yuv08-baz.css';
import '../../css/f/f70tqqb_s.css';
import '../../css/s/syj0bwq2w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yuv08-baz"/><rect class="f70tqqb_s"/><path class="syj0bwq2w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:integration" /></template>
