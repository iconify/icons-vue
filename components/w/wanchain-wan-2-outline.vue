<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xlh5qeb3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xlh5qeb3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wanchain-wan-2-outline" /></template>
