<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9o9_6bhh.css';
import '../../css/d/didmv4rqr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r9o9_6bhh"/><path class="didmv4rqr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:camera-duo-stroke" /></template>
