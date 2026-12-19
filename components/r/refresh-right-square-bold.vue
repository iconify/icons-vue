<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j4zi6dibb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j4zi6dibb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-right-square-bold" /></template>
