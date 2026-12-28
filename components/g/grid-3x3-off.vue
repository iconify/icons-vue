<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y3ebahe-b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y3ebahe-b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:grid-3x3-off" /></template>
