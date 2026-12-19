<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n88jdizcl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n88jdizcl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:flag-bold" /></template>
