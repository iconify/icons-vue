<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ylzakjb8x.css';
import '../../css/a/amg1rwo6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ylzakjb8x"/><path class="amg1rwo6z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alert-triangle-contrast" /></template>
