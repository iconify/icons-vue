<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xfyb_0b4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xfyb_0b4x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-circle-horiz-line" /></template>
