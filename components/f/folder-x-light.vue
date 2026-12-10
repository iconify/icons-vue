<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z7ym7yo4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="z7ym7yo4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-x-light" /></template>
