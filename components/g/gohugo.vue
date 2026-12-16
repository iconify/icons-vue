<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yfi4j_bxl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yfi4j_bxl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:gohugo" /></template>
