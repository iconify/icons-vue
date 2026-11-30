<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xeb4awugz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xeb4awugz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nestjs-logo" /></template>
