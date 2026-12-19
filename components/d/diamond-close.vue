<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ni_-rbbzc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ni_-rbbzc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-close" /></template>
