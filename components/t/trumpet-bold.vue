<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vad9e6ofb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="vad9e6ofb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trumpet-bold" /></template>
