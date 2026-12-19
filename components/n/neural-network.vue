<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mq6o3j02e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mq6o3j02e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:neural-network" /></template>
