<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zlw8gib0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zlw8gib0m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:earth-swap" /></template>
