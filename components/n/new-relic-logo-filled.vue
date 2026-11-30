<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vwl1ccbvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vwl1ccbvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:new-relic-logo-filled" /></template>
