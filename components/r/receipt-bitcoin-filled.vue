<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xie5v2bxq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xie5v2bxq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:receipt-bitcoin-filled" /></template>
