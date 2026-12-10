<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrykb0o3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="vrykb0o3e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:line-weight" /></template>
