<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vy6cpbcbr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vy6cpbcbr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:corner-right-down" /></template>
