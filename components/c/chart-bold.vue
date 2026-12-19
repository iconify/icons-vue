<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ypsy0rbqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ypsy0rbqi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chart-bold" /></template>
