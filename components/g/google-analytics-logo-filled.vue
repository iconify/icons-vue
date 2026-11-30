<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e0lzlgb7w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e0lzlgb7w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:google-analytics-logo-filled" /></template>
