<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ln6nu2bjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ln6nu2bjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:appium-logo-filled" /></template>
