<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ozb1e9b5q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ozb1e9b5q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-insert-row-after" /></template>
