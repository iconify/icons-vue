<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hbzef0b7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hbzef0b7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chess-queen" /></template>
