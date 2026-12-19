<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/do2x3_2yf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="do2x3_2yf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-pencil" /></template>
