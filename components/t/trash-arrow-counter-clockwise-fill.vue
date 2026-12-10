<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_v43ebit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="x_v43ebit"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-counter-clockwise-fill" /></template>
