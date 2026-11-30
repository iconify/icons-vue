<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yjuq4-bja.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yjuq4-bja"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:omega" /></template>
