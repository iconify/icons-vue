<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i-2g2pagg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="i-2g2pagg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-x-fill" /></template>
