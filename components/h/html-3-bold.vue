<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xpoezx2qr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xpoezx2qr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:html-3-bold" /></template>
