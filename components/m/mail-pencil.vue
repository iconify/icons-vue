<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yd4h23mea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yd4h23mea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:mail-pencil" /></template>
