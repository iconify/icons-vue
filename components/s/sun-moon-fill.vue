<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ybp422bhj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ybp422bhj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:sun-moon-fill" /></template>
