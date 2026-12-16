<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wewe2t77p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wewe2t77p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:map-pin-house-gloss" /></template>
