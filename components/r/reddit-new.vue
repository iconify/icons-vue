<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wj_dyvyed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wj_dyvyed"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:reddit-new" /></template>
