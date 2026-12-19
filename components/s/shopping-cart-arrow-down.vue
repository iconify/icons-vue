<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0m_9qbvd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0m_9qbvd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shopping-cart-arrow-down" /></template>
