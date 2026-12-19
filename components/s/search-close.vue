<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xy8cwcm8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xy8cwcm8v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-close" /></template>
