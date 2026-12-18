<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kcfb-z5mi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kcfb-z5mi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:bluetooth-on" /></template>
