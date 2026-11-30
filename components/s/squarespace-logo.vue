<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xu_ogf1qd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xu_ogf1qd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:squarespace-logo" /></template>
