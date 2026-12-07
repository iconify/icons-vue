<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b36039b0x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b36039b0x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:bot-plus" /></template>
