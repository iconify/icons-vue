<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkzc22bgv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkzc22bgv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rectangle-tall-stacked-2" /></template>
