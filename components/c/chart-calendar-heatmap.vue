<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhvqx7bsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhvqx7bsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-calendar-heatmap" /></template>
