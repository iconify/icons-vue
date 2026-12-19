<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r5a0mcbwx.css';
import '../../css/o/oj7uxbvhy.css';
import '../../css/g/gpir_x_jl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r5a0mcbwx"/><path class="oj7uxbvhy"/><path class="gpir_x_jl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:book-saved-broken" /></template>
