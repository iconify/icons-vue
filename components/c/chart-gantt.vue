<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p-v83rbqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p-v83rbqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:chart-gantt" /></template>
