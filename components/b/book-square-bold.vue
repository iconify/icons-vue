<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rk9e65b4z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rk9e65b4z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:book-square-bold" /></template>
