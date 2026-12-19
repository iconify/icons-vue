<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yiymky9ak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yiymky9ak"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-table-2" /></template>
