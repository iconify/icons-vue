<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hhyu036_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hhyu036_i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:wallet-off-solid" /></template>
