<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ri2d-z5-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ri2d-z5-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:link-circle-bold" /></template>
