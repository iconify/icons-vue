<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/soo5d494k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="soo5d494k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-left-line" /></template>
