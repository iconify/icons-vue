<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/esbyap29m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="esbyap29m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-text-2-bold" /></template>
