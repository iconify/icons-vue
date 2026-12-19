<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uxm74urcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uxm74urcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-bar-no-axes" /></template>
