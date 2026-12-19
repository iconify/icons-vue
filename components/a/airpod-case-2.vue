<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d4jge1bic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d4jge1bic"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:airpod-case-2" /></template>
