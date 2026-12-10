<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lgdt7izhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="lgdt7izhc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-minus-bold" /></template>
