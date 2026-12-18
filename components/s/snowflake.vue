<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vxj_d7bmg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vxj_d7bmg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:snowflake" /></template>
