<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fraqmmbfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fraqmmbfw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:home-line-vert-short" /></template>
