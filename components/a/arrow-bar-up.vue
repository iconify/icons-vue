<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o2-j60ptv.css';
import '../../css/s/srlxvmbyg.css';
import '../../css/t/tnrvpm1up.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o2-j60ptv"/><path class="srlxvmbyg"/><path class="tnrvpm1up"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:arrow-bar-up" /></template>
