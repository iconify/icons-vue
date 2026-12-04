<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uo4vui4ds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uo4vui4ds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:outlet-type-f-solid" /></template>
