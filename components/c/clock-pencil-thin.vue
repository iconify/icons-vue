<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j07ay-bug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="j07ay-bug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pencil-thin" /></template>
