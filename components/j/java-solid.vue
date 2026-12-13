<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/th_mbh73b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="th_mbh73b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:java-solid" /></template>
