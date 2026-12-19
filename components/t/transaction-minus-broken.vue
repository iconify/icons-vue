<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yc1kp2jug.css';
import '../../css/r/riuro9hsb.css';
import '../../css/u/us3sk-5dy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yc1kp2jug"/><path class="riuro9hsb"/><path class="us3sk-5dy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:transaction-minus-broken" /></template>
