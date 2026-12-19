<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tuafw8bqb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tuafw8bqb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-flow-left" /></template>
