<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/skrh55bab.css';
import '../../css/w/wwll47b6k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="skrh55bab"/><path class="wwll47b6k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:snowflake-duo-stroke" /></template>
