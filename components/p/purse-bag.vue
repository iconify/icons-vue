<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dngz5cbnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dngz5cbnz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:purse-bag" /></template>
