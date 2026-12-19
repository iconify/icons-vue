<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rofn3zznc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rofn3zznc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wanchain-wan-bold" /></template>
