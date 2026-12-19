<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wqx9tabiq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wqx9tabiq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:fork-knife" /></template>
