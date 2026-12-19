<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zh-45bb0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zh-45bb0r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-carousel-vert" /></template>
