<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uq0fz3bxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uq0fz3bxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:puzzle" /></template>
