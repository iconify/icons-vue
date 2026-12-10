<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/ho6pxhior.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ho6pxhior"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-counter-clockwise-thin" /></template>
