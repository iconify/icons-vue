<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkjbwd1qm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkjbwd1qm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-square-right-bold" /></template>
