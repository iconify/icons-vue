<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xvosir0lj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xvosir0lj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:send-sqaure-2-bold" /></template>
