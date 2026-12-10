<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y016zncvv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="y016zncvv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:chart-gantt-light" /></template>
