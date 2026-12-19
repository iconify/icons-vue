<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fxlsa4wmb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fxlsa4wmb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-video-pencil-simple" /></template>
