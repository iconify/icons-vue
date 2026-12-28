<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/siv9uspcb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="siv9uspcb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:square-text-align-middle-left" /></template>
