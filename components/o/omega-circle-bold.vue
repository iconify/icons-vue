<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbwqh4ban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vbwqh4ban"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:omega-circle-bold" /></template>
