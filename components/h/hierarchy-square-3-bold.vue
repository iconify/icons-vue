<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-d1gxbbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-d1gxbbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hierarchy-square-3-bold" /></template>
