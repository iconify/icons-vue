<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wpaz_gsnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wpaz_gsnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:serverless-logo" /></template>
