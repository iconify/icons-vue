<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tktyx0bog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tktyx0bog"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:trending-down" /></template>
