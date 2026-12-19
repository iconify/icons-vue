<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l2zge5jhy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l2zge5jhy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:centerline-dashed-vert" /></template>
