<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bg31cd8zx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bg31cd8zx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:percentage-square-bold" /></template>
