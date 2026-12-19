<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c9asumbfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c9asumbfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wanchain-wan-2" /></template>
