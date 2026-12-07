<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aw21km8yh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aw21km8yh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="codex:pie-chart" /></template>
