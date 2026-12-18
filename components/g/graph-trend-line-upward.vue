<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j9ybh9b0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j9ybh9b0l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:graph-trend-line-upward" /></template>
