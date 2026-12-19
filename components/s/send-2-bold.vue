<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h3ib785wo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h3ib785wo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:send-2-bold" /></template>
