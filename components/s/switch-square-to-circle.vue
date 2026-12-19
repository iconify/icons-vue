<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xg01z8bhx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xg01z8bhx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:switch-square-to-circle" /></template>
