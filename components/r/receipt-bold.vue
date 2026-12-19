<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jdhipwbjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jdhipwbjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-bold" /></template>
