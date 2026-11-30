<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jotf7x4ho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jotf7x4ho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:trapezoid" /></template>
