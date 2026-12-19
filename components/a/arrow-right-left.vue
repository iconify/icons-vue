<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iyt_v3bxj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iyt_v3bxj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-right-left" /></template>
