<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbj45_biv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vbj45_biv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ruler-bold" /></template>
