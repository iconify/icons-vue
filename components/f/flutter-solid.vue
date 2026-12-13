<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nje1pegzu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nje1pegzu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:flutter-solid" /></template>
