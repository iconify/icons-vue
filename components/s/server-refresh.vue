<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yqa9oebpr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yqa9oebpr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-refresh" /></template>
