<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wc36dtb_y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wc36dtb_y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-bottom" /></template>
