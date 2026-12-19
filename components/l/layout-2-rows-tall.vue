<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zajftyb9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zajftyb9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-2-rows-tall" /></template>
