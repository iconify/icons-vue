<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ku5o7qupi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ku5o7qupi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-usdc" /></template>
