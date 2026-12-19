<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pahw_8b0j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pahw_8b0j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shopping-cart-arrow-up" /></template>
