<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ysn3grbgu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ysn3grbgu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:selenium-logo" /></template>
