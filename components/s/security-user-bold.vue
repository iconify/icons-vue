<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hjfb2kbwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hjfb2kbwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-user-bold" /></template>
