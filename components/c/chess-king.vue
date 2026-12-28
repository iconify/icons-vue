<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ydtvu0rmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ydtvu0rmy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:chess-king" /></template>
