<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p_zj6lb6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p_zj6lb6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chart-line-up-no-axes" /></template>
