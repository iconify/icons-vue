<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t8wr8qtoq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t8wr8qtoq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-refresh" /></template>
