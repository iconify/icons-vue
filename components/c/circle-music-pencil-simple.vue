<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e9xyqvbqf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e9xyqvbqf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-music-pencil-simple" /></template>
