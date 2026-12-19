<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cqj1g2bxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cqj1g2bxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-ellipse-horiz-line" /></template>
