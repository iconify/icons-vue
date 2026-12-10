<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vqoax9bpp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="vqoax9bpp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-arrow-down-light" /></template>
