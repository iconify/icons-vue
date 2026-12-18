<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jan10ccei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jan10ccei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:diamond" /></template>
