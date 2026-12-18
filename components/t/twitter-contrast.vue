<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hnyrtt1wy.css';
import '../../css/d/dbxxbsyiw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hnyrtt1wy"/><path class="dbxxbsyiw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:twitter-contrast" /></template>
