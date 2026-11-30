<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/te2le3s8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="te2le3s8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pydantic-logo" /></template>
