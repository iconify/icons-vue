<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i5q4aqugf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i5q4aqugf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:star-sparkles-3" /></template>
