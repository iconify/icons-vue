<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fg4t7bcir.css';
import '../../css/m/m7qezbc5p.css';
import '../../css/k/k4k4exb0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fg4t7bcir"/><path class="m7qezbc5p"/><path class="k4k4exb0q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:lock" /></template>
