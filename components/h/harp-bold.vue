<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rii6_wb5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="rii6_wb5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:harp-bold" /></template>
