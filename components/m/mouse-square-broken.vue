<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bhw7iybis.css';
import '../../css/q/qapithofq.css';
import '../../css/h/hagf1_bsa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bhw7iybis"/><path class="qapithofq"/><path class="hagf1_bsa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:mouse-square-broken" /></template>
