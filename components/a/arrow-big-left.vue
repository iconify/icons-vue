<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/onr4l8b4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="onr4l8b4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:arrow-big-left" /></template>
