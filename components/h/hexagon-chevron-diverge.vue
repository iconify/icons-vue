<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vvft2ccty.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vvft2ccty"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-chevron-diverge" /></template>
