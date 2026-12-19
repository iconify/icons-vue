<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/feghn89_q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="feghn89_q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-settings" /></template>
