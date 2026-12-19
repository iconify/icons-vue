<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fmp5nub3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fmp5nub3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-lock" /></template>
