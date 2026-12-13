<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/up01_ibel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="up01_ibel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chevrons-down-up" /></template>
