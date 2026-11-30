<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p7936sd3b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p7936sd3b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-echarts-logo-filled" /></template>
