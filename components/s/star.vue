<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w-aorfbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w-aorfbqj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:star" /></template>
