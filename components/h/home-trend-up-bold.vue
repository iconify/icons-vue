<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eeyyupbyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eeyyupbyf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:home-trend-up-bold" /></template>
