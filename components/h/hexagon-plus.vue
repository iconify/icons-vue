<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d8qnbtbkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d8qnbtbkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hexagon-plus" /></template>
