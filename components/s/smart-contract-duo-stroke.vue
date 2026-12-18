<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fd0mxhbci.css';
import '../../css/z/zm20zu2_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fd0mxhbci"/><path class="zm20zu2_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:smart-contract-duo-stroke" /></template>
