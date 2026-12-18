<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i2tzyprvm.css';
import '../../css/m/me9c2sbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i2tzyprvm"/><path class="me9c2sbdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:behance-duo-stroke" /></template>
