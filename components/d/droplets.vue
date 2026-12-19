<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w8cfxob2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w8cfxob2u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:droplets" /></template>
