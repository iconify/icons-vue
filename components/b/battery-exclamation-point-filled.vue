<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yotvht8xs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yotvht8xs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:battery-exclamation-point-filled" /></template>
