<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eeeagebxh.css';
import '../../css/x/xu1fe8k_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eeeagebxh"/><path class="xu1fe8k_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:settings-01-duo-solid" /></template>
