<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yom_tzbxy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yom_tzbxy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-add-bold" /></template>
