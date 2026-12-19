<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/px6xfhanh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="px6xfhanh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:smallcaps-bold" /></template>
