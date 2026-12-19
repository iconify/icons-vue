<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6_w7acyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x6_w7acyb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-dots" /></template>
