<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jiattgb8x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jiattgb8x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:yin-yang" /></template>
