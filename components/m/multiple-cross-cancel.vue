<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1r26eb2z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1r26eb2z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel" /></template>
