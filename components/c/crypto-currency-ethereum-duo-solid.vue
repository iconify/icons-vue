<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f886z5bhy.css';
import '../../css/y/yusqf1ftf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f886z5bhy"/><path class="yusqf1ftf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-ethereum-duo-solid" /></template>
