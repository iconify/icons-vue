<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/noj7oft_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="noj7oft_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stack-4" /></template>
