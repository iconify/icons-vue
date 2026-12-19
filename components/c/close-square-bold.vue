<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/npw91i5cr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="npw91i5cr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:close-square-bold" /></template>
