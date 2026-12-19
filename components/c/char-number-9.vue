<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d_ko4qzrx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d_ko4qzrx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-number-9" /></template>
