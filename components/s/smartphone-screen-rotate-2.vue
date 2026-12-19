<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gt7putnge.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gt7putnge"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-screen-rotate-2" /></template>
