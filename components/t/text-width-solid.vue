<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ynmq1db3k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ynmq1db3k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:text-width-solid" /></template>
