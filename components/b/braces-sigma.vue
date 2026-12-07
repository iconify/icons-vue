<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqw_jxz5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqw_jxz5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:braces-sigma" /></template>
