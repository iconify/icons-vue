<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yfj9p5bxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yfj9p5bxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bucket-storage" /></template>
