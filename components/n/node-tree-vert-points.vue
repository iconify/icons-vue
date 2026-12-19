<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o05rzsbks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o05rzsbks"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:node-tree-vert-points" /></template>
