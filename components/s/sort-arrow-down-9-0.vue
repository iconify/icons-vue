<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q_pn4-bcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q_pn4-bcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-down-9-0" /></template>
