<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yx8dw4-lz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="yx8dw4-lz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-star-light" /></template>
