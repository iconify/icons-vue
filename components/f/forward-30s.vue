<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j8tx_b_hk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j8tx_b_hk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:forward-30s" /></template>
