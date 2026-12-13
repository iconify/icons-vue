<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c201mrift.css';
import '../../css/m/m47midzaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c201mrift secondary"/><path class="m47midzaa primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vercel-duo" /></template>
