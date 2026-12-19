<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hn1wb4bdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hn1wb4bdh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:credit-card-refresh" /></template>
