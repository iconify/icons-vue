<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y2jhzwwgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="y2jhzwwgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-clock-fill" /></template>
