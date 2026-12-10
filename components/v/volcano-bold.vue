<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oy8dqym2n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="oy8dqym2n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:volcano-bold" /></template>
