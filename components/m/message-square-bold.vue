<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ib7ul5jek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ib7ul5jek"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-square-bold" /></template>
