<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fvd9v8asp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fvd9v8asp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:beach-ball" /></template>
