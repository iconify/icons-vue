<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m5izxujgs.css';
import '../../css/u/uyno2hbgf.css';
import '../../css/n/n_ydu6bge.css';
import '../../css/n/nfy1apbww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m5izxujgs"/><path class="uyno2hbgf"/><path class="n_ydu6bge"/><path class="nfy1apbww"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chart-square-broken" /></template>
