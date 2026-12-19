<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u4fy4osrd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u4fy4osrd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-dashed-arrow-right" /></template>
