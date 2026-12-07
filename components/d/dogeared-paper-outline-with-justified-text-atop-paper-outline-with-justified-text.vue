<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d6useccrb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="d6useccrb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:dogeared-paper-outline-with-justified-text-atop-paper-outline-with-justified-text" /></template>
