<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g17034blh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g17034blh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:bluetooth" /></template>
