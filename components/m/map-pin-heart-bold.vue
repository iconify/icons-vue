<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v65w5yvjv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="v65w5yvjv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-heart-bold" /></template>
