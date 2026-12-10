<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/shqw4zbcq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="shqw4zbcq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:folder-x" /></template>
