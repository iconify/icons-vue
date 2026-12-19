<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/ve1ivbzfd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ve1ivbzfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:eraser-type-paragraph-character-bold" /></template>
