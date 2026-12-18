<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rg5ivve-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rg5ivve-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eraser-line" /></template>
