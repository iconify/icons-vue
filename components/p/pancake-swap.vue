<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gubnsbkcj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gubnsbkcj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="token:pancake-swap" /></template>
