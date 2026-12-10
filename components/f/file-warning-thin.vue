<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wln1sybas.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="wln1sybas"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-warning-thin" /></template>
