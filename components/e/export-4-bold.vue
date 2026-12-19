<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lrq8nkbbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrq8nkbbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:export-4-bold" /></template>
