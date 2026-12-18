<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dy34s38km.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dy34s38km"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-up" /></template>
