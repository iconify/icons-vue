<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/luxxweebl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="luxxweebl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-open-arrow-down" /></template>
