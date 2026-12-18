<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bkbd6gbrr.css';
import '../../css/p/pd6e0tbfj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bkbd6gbrr"/><path class="pd6e0tbfj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-ethereum-duo-stroke" /></template>
