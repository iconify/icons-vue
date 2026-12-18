<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l4fsjcckh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l4fsjcckh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:link-chain-horizontal" /></template>
