<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jc68_5vxo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jc68_5vxo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:arch-linux-solid" /></template>
