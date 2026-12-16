<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qz0me36sa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qz0me36sa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:whale" /></template>
