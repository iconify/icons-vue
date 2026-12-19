<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hagf1_bsa.css';
import '../../css/f/fhlc-pbvp.css';
import '../../css/s/soeookbjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hagf1_bsa"/><path class="fhlc-pbvp"/><path class="soeookbjd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mouse-circle-broken" /></template>
