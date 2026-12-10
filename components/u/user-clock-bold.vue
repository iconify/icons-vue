<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u-w35yb8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="u-w35yb8n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-clock-bold" /></template>
