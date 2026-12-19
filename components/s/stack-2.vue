<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lk769hbuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lk769hbuz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:stack-2" /></template>
