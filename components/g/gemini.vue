<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h4ok7-bzb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h4ok7-bzb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="reicon:gemini" /></template>
