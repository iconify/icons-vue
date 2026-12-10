<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxook8boy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="nxook8boy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:envelope-plus-bold" /></template>
