<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/adx4dibci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="adx4dibci"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:wallet" /></template>
