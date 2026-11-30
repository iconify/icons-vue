<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ax2sx9iao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ax2sx9iao"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mui-logo" /></template>
