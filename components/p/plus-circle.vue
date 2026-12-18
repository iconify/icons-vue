<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hzlaw0b_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hzlaw0b_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus-circle" /></template>
