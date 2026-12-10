<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hf7i50oux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="hf7i50oux"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-x" /></template>
