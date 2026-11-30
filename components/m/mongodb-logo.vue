<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hb8yzbs4m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hb8yzbs4m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mongodb-logo" /></template>
