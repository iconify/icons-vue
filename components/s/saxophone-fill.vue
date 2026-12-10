<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y4ceotrgf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="y4ceotrgf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:saxophone-fill" /></template>
