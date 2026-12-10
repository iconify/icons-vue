<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uv8qoibhf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="uv8qoibhf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flag-slash-bold" /></template>
