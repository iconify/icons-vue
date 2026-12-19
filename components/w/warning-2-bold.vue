<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u79murnwu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u79murnwu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:warning-2-bold" /></template>
