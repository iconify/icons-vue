<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p25fb_6yg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p25fb_6yg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:liquibase-logo" /></template>
