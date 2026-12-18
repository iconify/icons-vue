<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y1tq_jblw.css';
import '../../css/e/ed7snpunz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y1tq_jblw"/><path class="ed7snpunz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:download-bar-down-contrast" /></template>
