<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tsl872qbb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tsl872qbb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:line-arrow-right-bold" /></template>
