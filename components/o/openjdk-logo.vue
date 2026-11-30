<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v18uwebkp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v18uwebkp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openjdk-logo" /></template>
