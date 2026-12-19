<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vrnlz17uu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vrnlz17uu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangles-switch" /></template>
