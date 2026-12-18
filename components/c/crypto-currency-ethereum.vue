<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zh_xebbcb.css';
import '../../css/q/qe3aczbcu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zh_xebbcb"/><path class="qe3aczbcu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-ethereum" /></template>
