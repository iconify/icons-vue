<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ojxtg4rze.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ojxtg4rze"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-snow-heavy" /></template>
