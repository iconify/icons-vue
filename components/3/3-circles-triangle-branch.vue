<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xxdjqfbaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xxdjqfbaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-circles-triangle-branch" /></template>
