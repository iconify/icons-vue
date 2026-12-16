<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i8qp7bbnh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i8qp7bbnh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:badge-check" /></template>
