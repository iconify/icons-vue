<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vy7htushq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vy7htushq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-down-up" /></template>
