<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m9p92up1o.css';
import '../../css/c/cy7hgibrj.css';
import '../../css/m/m5j3jabft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m9p92up1o"/><path class="cy7hgibrj"/><path class="m5j3jabft"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cylinder" /></template>
