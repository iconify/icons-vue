<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pyo4371yl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pyo4371yl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:line-arrow-down-bold" /></template>
