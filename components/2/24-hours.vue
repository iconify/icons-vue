<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfmtbstwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pfmtbstwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:24-hours" /></template>
