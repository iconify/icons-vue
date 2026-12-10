<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e38_8acvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="e38_8acvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:mountain-thin" /></template>
