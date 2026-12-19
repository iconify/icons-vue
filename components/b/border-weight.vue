<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vy4e5qkxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vy4e5qkxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-weight" /></template>
