<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cl9152byw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cl9152byw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-tree" /></template>
