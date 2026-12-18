<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bu6_g78kh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bu6_g78kh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:move-diagonal" /></template>
