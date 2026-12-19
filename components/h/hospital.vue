<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q4ozrq93u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q4ozrq93u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:hospital" /></template>
