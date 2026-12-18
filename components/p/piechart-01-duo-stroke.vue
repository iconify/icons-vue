<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ccfpb9btq.css';
import '../../css/y/yismn31ky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ccfpb9btq"/><path class="yismn31ky"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:piechart-01-duo-stroke" /></template>
