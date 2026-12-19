<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ys26hdwfx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ys26hdwfx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chart-column" /></template>
