<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pg8_qj_ja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pg8_qj_ja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dynatrace-logo-filled" /></template>
