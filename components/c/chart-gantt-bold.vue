<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ut438cb5g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ut438cb5g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:chart-gantt-bold" /></template>
