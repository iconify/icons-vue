<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dpxzgbclb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dpxzgbclb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mongodb-solid" /></template>
