<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zb5bm8byd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zb5bm8byd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:music-bold" /></template>
