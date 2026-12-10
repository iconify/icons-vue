<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fm-nvgb9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fm-nvgb9r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-x-bold" /></template>
