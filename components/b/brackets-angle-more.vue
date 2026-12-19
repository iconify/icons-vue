<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dl2ttgben.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dl2ttgben"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:brackets-angle-more" /></template>
