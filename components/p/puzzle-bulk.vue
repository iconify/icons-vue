<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrsvcd7zy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrsvcd7zy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:puzzle-bulk" /></template>
