<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/od9ydcbzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="od9ydcbzs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:book-heart-solid" /></template>
