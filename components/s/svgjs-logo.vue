<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-4lalb3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-4lalb3u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:svgjs-logo" /></template>
