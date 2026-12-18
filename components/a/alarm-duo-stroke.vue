<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ri7eyjcjv.css';
import '../../css/b/bfr--nb5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ri7eyjcjv"/><path class="bfr--nb5p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alarm-duo-stroke" /></template>
