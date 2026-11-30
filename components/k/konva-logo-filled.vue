<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ygnu6ibgb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ygnu6ibgb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:konva-logo-filled" /></template>
