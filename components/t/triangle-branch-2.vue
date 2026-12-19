<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o9lb4ccxt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o9lb4ccxt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:triangle-branch-2" /></template>
