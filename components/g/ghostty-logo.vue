<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yecn97wti.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yecn97wti"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ghostty-logo" /></template>
