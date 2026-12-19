<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/ps5q7eb4l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ps5q7eb4l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-plus" /></template>
