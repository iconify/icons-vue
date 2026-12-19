<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vhrxss1hf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vhrxss1hf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-line-down" /></template>
