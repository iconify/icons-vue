<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sqcqk5b7i.css';
import '../../css/k/k2hw1sbrc.css';
import '../../css/y/yel_1tu3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sqcqk5b7i"/><path class="k2hw1sbrc"/><path class="yel_1tu3x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:undo-broken" /></template>
