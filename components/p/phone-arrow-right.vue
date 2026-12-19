<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jdrqjeo3a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jdrqjeo3a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:phone-arrow-right" /></template>
