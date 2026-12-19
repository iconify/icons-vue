<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qu9oy5blr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qu9oy5blr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:translate-4" /></template>
