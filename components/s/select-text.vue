<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vn1a9mbbh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vn1a9mbbh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:select-text" /></template>
