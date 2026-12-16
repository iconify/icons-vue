<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ly799t41l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ly799t41l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:messages-square-gloss" /></template>
