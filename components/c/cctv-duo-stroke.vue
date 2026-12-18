<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yv7q5n-vq.css';
import '../../css/z/zaapd9bsj.css';
import '../../css/u/utph9bc6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yv7q5n-vq"/><path class="zaapd9bsj"/><path class="utph9bc6y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:cctv-duo-stroke" /></template>
