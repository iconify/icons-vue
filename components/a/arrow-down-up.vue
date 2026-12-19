<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tqqlhbbiq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tqqlhbbiq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:arrow-down-up" /></template>
