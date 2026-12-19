<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yr_g-kbmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yr_g-kbmt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:collapse-cardinal" /></template>
