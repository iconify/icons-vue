<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iwn5836wb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iwn5836wb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-key" /></template>
