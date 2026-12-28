<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r22dll1oz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r22dll1oz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:book-exclamation-point" /></template>
