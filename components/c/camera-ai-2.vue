<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jyn-mbbze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jyn-mbbze"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:camera-ai-2" /></template>
