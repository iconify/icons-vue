<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eq-ejpbou.css';
import '../../css/q/qz1xbobcz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eq-ejpbou"/><path class="qz1xbobcz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:whatsapp-duo-stroke" /></template>
