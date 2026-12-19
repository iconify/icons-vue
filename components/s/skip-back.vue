<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zyoaknb8d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zyoaknb8d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:skip-back" /></template>
