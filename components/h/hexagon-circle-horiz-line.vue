<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m83vwgbei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m83vwgbei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-circle-horiz-line" /></template>
