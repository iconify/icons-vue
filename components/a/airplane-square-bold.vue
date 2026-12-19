<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/imhw-cjdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="imhw-cjdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:airplane-square-bold" /></template>
