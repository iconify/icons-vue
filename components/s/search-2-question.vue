<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mcr4ahb5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mcr4ahb5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:search-2-question" /></template>
