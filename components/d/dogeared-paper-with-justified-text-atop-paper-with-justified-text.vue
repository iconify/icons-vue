<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mf7txso7q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="mf7txso7q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper-with-justified-text-atop-paper-with-justified-text" /></template>
