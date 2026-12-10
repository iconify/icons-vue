<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d06h6gbai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="d06h6gbai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-magnifying-glass-thin" /></template>
