<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfg9psbtb.css';
import '../../css/y/ysycwcddc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfg9psbtb"/><path class="ysycwcddc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:graph-trend-line-duo-stroke" /></template>
