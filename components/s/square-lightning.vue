<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tq1kl3o3j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tq1kl3o3j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-lightning" /></template>
