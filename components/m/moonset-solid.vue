<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dam1o9_5e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dam1o9_5e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:moonset-solid" /></template>
