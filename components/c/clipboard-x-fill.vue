<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5e7j9o4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="l5e7j9o4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clipboard-x-fill" /></template>
