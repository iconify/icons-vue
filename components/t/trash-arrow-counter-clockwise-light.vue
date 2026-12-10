<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yozvcbqld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="yozvcbqld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-counter-clockwise-light" /></template>
