<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dskkmh8te.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dskkmh8te"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone" /></template>
