<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c9wiuybfl.css';
import '../../css/d/dxon-mtqm.css';
import '../../css/y/yirxaabex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c9wiuybfl"/><path class="dxon-mtqm"/><path class="yirxaabex"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:grid-2-broken" /></template>
