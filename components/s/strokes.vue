<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ru0_9qa7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ru0_9qa7l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:strokes" /></template>
